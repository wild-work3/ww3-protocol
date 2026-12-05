# 插件工具总线（`manifest.tools[]` + `/tools/*`）

> **状态**：契约已冻结（W3-66），形态已收敛（**W3-67：只保留一种执行方式**）。
> 本文是**唯一权威**。早期那份「技能注入拦截器设计」是历史提案，已从主仓 `docs/` 移出（现只留在工作区 `backup/`，不进任何 git 仓），形状一律以本文为准。
> 相关文档：`PLUGIN_PROTOCOL.md §5.9`（指针）、`PLUGIN_CLI.md §2`（命令契约）。
>
> **需求来源**：插件已经有一批控制面方法（models/auth/credits/conv…），但 agent 类客户端没法发现与调用它们——
> 缺一层"机器可读的目录 + 统一的调用入口"。于是让插件在 manifest 里**给既有方法贴标签**，
> 由 gateway 渲染成 `/tools/*`；core 负责开关（默认关，需人审）与派发。
> **设计取舍**：① **不新增执行路径**——工具只是既有方法的别名，并发/超时/errkind/trace 全部继承；
> ② **不按插件 kind 区分**——"只有工具、没有对话"也是一种正当插件；
> ③ **不做 shell 旁路**（早期 `exec.kind=cli` 已删）——参数是结构化 JSON，argv 拼装永远比它弱；
> ④ 每次调用（含失败、含被禁用）都落台账，因为审计对象是"调用尝试"而不是"成功调用"。
>
> **本文只写契约**（manifest 字段、校验规则、HTTP 形状、状态码、台账字段）。
> 参考实现里的类型名/函数名/调用栈都不是契约。

---

## 0. 一句话

插件可以在 manifest 里**声明若干"工具"**——每条工具是**一个既有的 `capabilities.control` 方法**加一层元数据
（描述 / 参数 Schema / 输出形态 / 超时 / 默认开关）。gateway 把它渲染成 agent 可直接调用的 HTTP 面
`GET|POST /tools/<plugin_id>/<tool_id>`；core 负责派发与开关。

**它不是新的 RPC 层，也不是新的执行路径**：派发**只有一条路**——按**控制面调用的同一路径**去调
`tool.method`。所以并发上限（`max_workers`）、批量间隔、超时、`errkind` 分类、`trace`、日志**全部自动继承**，没有旁路。

## 0.1 硬结论：**tool 不绑定插件分类**

`tools` 是**插件级能力**，与插件注册到哪些插槽正交：

- core 聚合时遍历**全部**已装插件（不按分类过滤），派发时也只看插件是否已装（同样不按分类）。
- 因此模型服务插件、拦截器插件，以及**"只有工具、没有对话"的插件**都能声明工具。
- "只有工具"的插件声明 `tools` 而不声明任何会话面能力（样板见 §5.1）。它必须实现的命令只有
  `manifest`；`call` 只会在工具被调用时被执行（每次一个方法），不存在"要实现整套对话"的问题。

## 0.2 为什么**只有一种**执行方式（W3-67）

早期版本有四种 `exec.kind`：`rpc` / `cli` / `http` / `doc`。实测后收敛为一种，理由逐条：

| 旧 kind | 结局 | 理由 |
|---|---|---|
| `cli` | **删** | spawn 插件自身命令，**绕开并发上限与批量间隔**；错误一律压成 `client`（丢掉 `session_dead`/`soft_rate`）；`output:json` 实际返回的是 JSON **字符串**；argv 模板表达不了数组参数（`images --ref a --ref b` 根本写不出来）；不受 `Registry.SetTrace` 管辖；还要多起一层进程。它唯一的独有价值是"让只实现 CLI 的插件也能被调用"——但**能写一个 CLI 子命令就能写一个 `call` 方法**，后者是契约、有结构化参数、有错误分类。适配责任在插件，不该由框架提供更弱的旁路。 |
| `http` | **删** | 从未实现（直接回 `not_supported`）。插件是进程，要调自己的 HTTP 在方法里调即可；复用 `serve` 通道会让 agent 调用面与浏览器页面面共用鉴权与进程生命周期（页面进程会随访问保活/回收）。 |
| `doc` | **删** | 不是"执行形态"，而是"**没有执行体**"。想发布知识就写 `description` 与 `/tools/<p>` 手册。 |
| `rpc` | **保留，且成为唯一形态** | 与 W3-20「一请求一进程 + 并发上限」、W3-59 trace、`errkind` 分类天然一致。 |

连带删除的死字段：`exec.args`（argv 模板）、`exec.stream`、`examples[]`、`output` 的 `file`/`stream`
（全都零消费者）。`output` 只剩 `json`（默认）/ `text`。

## 1. 事实层：`manifest.tools[]`

```jsonc
{
  "id": "chatgpt",
  "capabilities": {"control": ["models.list", "conv.list"], "conversation": ["chat.generate"]},
  "tools": [
    {
      "id": "conv-list",                 // ^[a-z][a-z0-9-]{1,40}$（2~41 字符，小写开头），插件内唯一
      "description": "列出网页版 AI 的历史对话标题与时间。",  // 必填非空；给人/模型看的那一行
      "params": {                        // 可选；参数 JSON Schema，**顶层必须是 object**
        "type": "object",
        "properties": {"limit": {"type": "integer", "default": 20}}
      },
      "method": "conv.list",             // 必填：控制面方法名，**必须**在 capabilities.control 里声明
      "output": "json",                  // 可选：json（默认）| text
      "timeout_seconds": 30,             // 0/缺省 = 用调用方默认（core 30s；gateway 60s+5s 兜底）
      "enable_policy": "default_off"    // required | default_on | default_off（缺省）
    }
  ]
}
```

字段级硬约束：

| 字段 | 约束 | 违反后果 |
|---|---|---|
| `id` | 匹配 `^[a-z][a-z0-9-]{1,40}$`；**同一插件内唯一** | 拒绝该工具 |
| `description` | 非空白 | 拒绝该工具 |
| `method` | **必填非空白**；且必须在该插件的 `capabilities.control` 里声明 | 结构校验只查必填；未声明能力 → 派发时 `not_supported`（501，不冷却不换号） |
| `params` | 若给，必须是合法 JSON 且顶层是**对象** | 拒绝该工具 |
| `output` | 空 或 `json` / `text` | 拒绝该工具 |
| `timeout_seconds` | 非负整数 | 拒绝该工具 |
| `enable_policy` | `required` / `default_on` / `default_off`，缺省 `default_off` | 非法值拒绝该工具 |
| `default_enabled` | 旧 manifest 兼容：仅缺少新字段时 true → `default_on`，false → `default_off` | — |

`required` 始终启用且不可关闭（旧配置中的 false 也无效）；`default_on` 默认开、可关闭；`default_off` 默认关、可开启。显式新字段优先。

**`exec` 子对象已不存在**。写老形状（`"exec":{"kind":"rpc","method":"…"}`）会因缺顶层 `method` 被判不合法
——**不做静默兼容**（W3-37 定案 4：ww3 尚未发版，契约演进一律 break）。

## 2. 派发路径（core）

### 2.1 前置检查（顺序固定）

1. 插件已装 → 否则 `not_found`（404）
2. 工具已声明 → 否则 `not_found`（404，文案「插件 X 未声明工具 Y」）
3. **有效开关为开**（`config.json` 的 `core.tools["<plugin_id>/<tool_id>"]`，缺键回落 `enable_policy`（旧 manifest 回落 `default_enabled`）；`required` 忽略关闭配置）→ 否则 core 回 `not_supported`
   （HTTP 403，文案「请在面板里开启」）。**未启用的调用也要落台账**——「被禁用的工具被反复敲」本身是审计对象，
   所以 gateway 的 `POST` 不拦未启用工具，一律转给 core 判定并记账（`GET` 仍然只列出已启用，agent 看不见）。
4. `params` 是 JSON 对象（缺省视为空对象）→ 否则 `bad_params`（400）
5. 超时：`timeout_seconds` 优先，缺省 **30s**（工具不是对话量级，**不得**沿用对话的 300s 级超时）
6. `method ∈ capabilities.control` → 否则 `not_supported`（501）
7. 通过**控制面调用的同一路径**执行 `method` —— **至此进入唯一执行路径**

该路径自动带来：每插件并发上限（`manifest.execution.max_workers`，缺省 4）、批量间隔、
一次性进程回收、`errkind` 提取、`--trace` 全链透传。

### 2.2 错误语义

错误 `kind` **原样上抛**，gateway 据此映射状态码（见 §3）。**绝不允许把 kind 压成通用的 `client`**——
那会让"账号登录态失效"（`session_dead`→401）看起来像"插件内部错误"（502）。

> 工具方法若"不支持"某参数组合，**要回 `not_supported` 而不是 `not_found`**：
> `not_found` 是「可轮转」类错误，会触发冷却 + 换号；`not_supported` 不会。

### 2.3 安全边界（硬约束）

- 工具入口按插件归类；需要凭据的工具声明 `account_required:true`。若调用方指定 `channel_id`，core 校验渠道归属并从该渠道账号池选账号；只有一个可用渠道实例且未指定凭据时可推断。**插件无渠道也允许持有凭据**：core 从该插件已登记的凭据中选取唯一一份；多份凭据时要求在工具参数中指定已保存的 `uid`，拒绝任意未登记标识。若既有渠道又有插件凭据，显式指定插件凭据优先；未指定时单渠道继续沿用渠道选号。身份仍由插件自身读取，core 不转发明文。渠道最近使用记录仅在当前 core 进程内，重启后重新选号。无需 `conversation_id`，也不保证与某一条具体对话绑定。
- core 将选中账号的插件侧 UID 放入控制面 `uid`，并注入该实例的有效 `config`（包含 core 级代理规则）；这两个字段由 core 拥有，调用方不得据此改选其他账号，也不得在工具的公开参数 Schema 中要求填写凭据。未声明账号需求的工具不注入这两个字段。只传凭据标识，绝不传凭据正文。
- 不提供标准模型对话能力、但需要账号的插件，账号选择配置 UI 暂缓；在可确定渠道与可用账号之前，调用必须明确失败，不可匿名回退。
- 工具**不提供任何 shell/argv 执行面**（`exec.kind=cli` 已删）——参数是 JSON，由插件自己解释。
- 工具缺省**关闭**（`enable_policy=default_off`），必须由用户在面板人审后开启：防止"装了插件就自动暴露执行面"。

## 3. HTTP 面（gateway，agent-facing）

| 端点 | 语义 | 落地 |
|---|---|---|
| `GET /tools` | **已启用**工具的目录（JSON 数组，禁用的不可见） | ✅ |
| `GET /tools/<plugin_id>/<tool_id>` | **工具详情（JSON）**：`plugin_id/tool_id/description/method/params/output/timeout_seconds/invoke{method,path,body,curl}` | ✅ |
| `POST /tools/<plugin_id>/<tool_id>` | 执行；body `{"params":{…}}` | ✅ |
| `GET /tools/<plugin_id>` | 单插件工具列表（`{plugin_id, tools:[…]}`，只含已启用） | ✅ |
| `GET /tools/<plugin_id>/<tool_id>/schema`、`?stream=1`、`/tools/openapi.json` | — | ❌ **明确不做**：详情里已有 `params` 全量 Schema；流式走 `chat.generate` |

- 派发一律经 **stdio IPC**（`tools.list` / `tools.invoke`）到 core，**不绕 HTTP 回环**（W3-62）。
  （"stdio IPC" 指 gateway ↔ core 这一层的传输（JSONL over stdin/stdout），与插件侧已删除的 `stdio` 运行形态无关。）
- **结果渲染由 `output` 决定**：
  - `json`（缺省）：原样回 `result` 的 JSON，`Content-Type: application/json`。**不猜、不解包。**
  - `text`：若 `result` 是 JSON 字符串则解包成纯文本，`Content-Type: text/plain`。
- 错误体统一 `{"ok":false,"error":"…"}`。
- 状态码映射：`not_supported`→501；`bad_params`/`content_blocked`/`model_blocked`/`prompt_too_long`/`image_invalid`/`passthrough`→400；
  `session_dead`/`auth`→401；`soft_rate`/`queued`→429；其余→502。
- **鉴权**：只受 `hostCheck`（默认仅回环）保护，**不引入第三套令牌**（用户定案 W3-69：
  不要 `skill_token`）。agent 与本程序同机时直接用回环即可；要跨机就把 gateway 关在
  自己的隧道里（tailscale / ssh -R / frp），**不要把监听改到 `0.0.0.0`**。

## 4. 管理面（core，浏览器）

| 端点 | 语义 |
|---|---|
| `GET /api/tools`（gateway 反代成 `/core/tools`） | **全量**工具 + 有效开关（面板视角，与 `/tools` 的"仅启用"不同） |
| `POST /api/tools/config` | `{plugin_id, tool_id, enabled}` → 写 `config.json` 的 `core.tools` 段并落盘；`required` 不可关闭 |
| `GET /api/tools/log?days=&limit=` | 调用台账：汇总（total/ok/failed/avg_ms/by_tool/by_plugin）+ `recent[]`（§5.3） |

`/api/tools/config` 会校验**工具确实存在**（不写幽灵开关）与 `tool_id` 正则。开关键是 `"<plugin_id>/<tool_id>"`
（**插件级**，不掺渠道实例 ID）。列表项含 `method`（展示"实际调哪个方法"）。

## 5. 样板

### 5.1 只有工具的插件（不需实现对话）

```jsonc
{ "id": "acp-bridge", "version": "1.0.0",
  "protocol": {"min": 1, "max": 1},
  "execution": {"control": "call", "conversation": "call", "max_workers": 2},
  "capabilities": {
    "control": ["agent.run"],                    // ← 工具指向的方法必须在这里
    "conversation": []                            // 刻意不声明 chat.generate
  },
  "tools": [
    {"id": "run-agent", "description": "把一段任务交给外部 ACP agent 执行并返回结果。",
     "params": {"type":"object","properties":{"task":{"type":"string"}},"required":["task"]},
     "method": "agent.run", "output": "json", "timeout_seconds": 300}
  ]}
```

它只需实现 `manifest` 命令与 `agent.run` 这一个方法。它不声明任何会话面能力，因此不会出现在
模型路由里（不存在「0 模型 0 账号的渠道」的表现）。

### 5.2 拦截器插件带工具（同一字段，与插件分类无关）

```jsonc
{ "id": "agent",
  "capabilities": {"control": ["guard.backtest"], "conversation": ["hook.stream"]},
  "tools": [{"id": "backtest", "description": "用历史日志回放一遍死循环判定。",
             "params": {"type":"object","properties":{"file":{"type":"string"}},"required":["file"]},
             "method": "guard.backtest"}]}
```

## 5.3 调用台账（审计流水）

每次 `POST /tools/<plugin>/<tool>`（**含失败**）都落一条：

```
<data>/stats/tool@<YYYYMMDD>.jsonl      一天一个文件，插件/工具名在行内
```

```jsonc
{"ts":"2026-11-26T23:04:34+08:00","plugin_id":"agent","tool_id":"check-text",
 "method":"guard.check","ok":true,"params_len":1401,"result_len":188,"time_ms":19,"source":"api"}
```

- **只记字节数与摘要**（`params_len`/`result_len`/`message`），**不落 `params`/`result` 原文**——
  工具参数里可能有用户数据（沿用「零 token 落盘」红线，见 `PLUGIN_CLI.md` §9）。
- 失败记 `ok=false` + `err_kind`（`not_supported`/`bad_params`/`session_dead`…），与 chat 错误同口径。
- 保留窗口与其它流水相同（`keepDays=7`，启动时清理）。
- 与 W3-40 的「两套并列口径」不冲突：这是 core 记账（`Book`），插件自记仍是 `<data>/stats/plugin@<id>@<day>.jsonl`。

**读取**：`GET /api/tools/log?days=7&limit=50`（gateway 反代成 `/core/tools/log`）→

```jsonc
{"days":7,"total":2,"ok":1,"failed":1,"avg_ms":9,
 "by_tool":[{"plugin_id":"agent","tool_id":"check-text","total":2,"ok":1,"failed":1,"avg_ms":9,"last_ts":"…"}],
 "by_plugin":[…],
 "recent":[{"ts":"…","plugin_id":"…","tool_id":"…","ok":false,"err_kind":"not_supported","time_ms":3}]}
```

## 5.4 仪表盘（插件贡献的 UI slot）

工具总线的**开关与台账**由一个主面板仪表盘呈现，由声明它的插件提供
（样板：`agent-hook` 的 `manifest.ui.main = [{id:"agent",title:"工具管理",entry:"index.html"}]`；页面内标题仍是「插件工具管理」，W3-79 改的是标签名）。

- 页面只读/写 **core 的管理面**（`/core/tools` 全量+开关、`/core/tools/config` 改开关、`/core/tools/log` 台账），
  不自己存状态——开关的唯一事实源是 `config.json` 的 `core.tools`。
- **配置也放这个页面**，不单独注册 `settings` slot（用户定案）。
- 页面在 gateway 的 iframe 里，所以对宿主的请求用**根绝对路径** `/core/...`（由浏览器发往宿主 origin）；
  只有文档内资源（`<script>`/`<link>`/`<img>`）必须用**相对路径**（§5.2 反代剥前缀）。

## 6. 与 `capabilities` 的关系

- **`method` 必须在 `capabilities.control` 里声明**——工具是"给已有能力贴标签"，不是"凭空造能力"。
  未声明 → 派发前就回 `not_supported`（不罚号、不冷却）。
- 工具本身**不进** `capabilities.control` / `conversation`——它是一份独立清单，别把 tool 名当方法名写进能力里。
- 插件没声明任何 conversation 能力 → core 不会把它纳入对话路由（当前 `route.candidates` 尚未按此过滤，见 §8 缺口 d）。

## 7. 校验清单（新增/改工具时逐条过）

1. `manifest --out` 里能看到 `tools[]`，且逐字段满足 §1 的硬约束（id / description / method / output / params）。
2. `method` 在 `capabilities.control` 里，且
   `echo '{"v":1,"id":"1","op":"invoke","method":"<m>","params":{}}' | x.exe call` 能跑通。
3. 工具方法**只返回业务 JSON**，日志一律走 stderr 与 `<data>/logs/`（否则结果里会混进日志）。
4. `enable_policy` 保持 `default_off`（除非有强理由且已在描述里说明风险）；`required` 不可关闭。
5. `description` 与 `params` 里**没有** `sk-` / `ghp_` / `Bearer ` 之类凭据形状（会被准入测试判 FAIL）。
6. `timeout_seconds` 与真实耗时匹配（生图 12~22s 这类必须显式给，别落回 30s）。
7. 若方法会因"渠道不支持"失败，回 `not_supported`（`Rotatable=false`），**不要回 `not_found`**。

## 8. 已知缺口（诚实清单）

| # | 缺口 | 影响 |
|---|---|---|
| a | `route.candidates` 不按 `HasConversation("chat.generate")` 过滤 | 给"仅工具插件"建了渠道实例后，请求可能被路由到它再失败（且 `not_found` 的 `Rotatable=true` 会劣化成冷却+换号） |
| b | `output=file` / `stream` 已删（无实现） | 工具只能一次性返回 JSON/文本；流式需求走 `chat.generate` / `hook.stream` |
| c | 无独立鉴权/独立 listener | `/tools/*` 只受 `hostCheck`（回环），远程 agent 需用户自带隧道（W3-69 定案：不做 `skill_token`） |

> 缺口 (a) 的正确姿势：插件若被误配成可对话渠道，**不要回 `not_found`**，要回 `not_supported`。
