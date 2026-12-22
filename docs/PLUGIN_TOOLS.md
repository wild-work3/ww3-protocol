# 插件工具总线（`manifest.tools[]` + `/tools/*`）

> **状态**：W3-96 定案（2026-12-18）。**本文是唯一权威**。
> 需求来源与设计取舍见文末「§10 决议与理由」；相关文档：`PLUGIN_CLI.md §2.3`（`tool` 命令）、
> `PLUGIN_PROTOCOL.md §5.9`（指针）、`PLUGIN_CLI.md §3`（标准开关）。
>
> **一句话**：插件在 manifest 里声明若干**工具**——每个工具是一条**插件自带的普通 CLI 命令**
> （`<plugin> tool --command <tool-id> -- <参数开关...>`），宿主（agent-hook）把 HTTP 的
> `POST /tools/<plugin>/<tool>` 按 manifest 契约转换成对这条 CLI 的调用。
> **工具不是 JSONL `call` 方法**：它是 **args 进、stdout 出一个 JSON、退出码结束** 的一进一出形态。
> 流式对话（`chat.generate`）与拦截器（`hook.stream`）才走 stdio JSONL 流式协议。

---

## 0. 两条通道，互不混同

| 形态 | 对象 | 协议 | 谁在用 |
|---|---|---|---|
| 对话 / 拦截器 / 控制面 | `chat.generate`、`hook.stream`、`models.list`、`auth.*`… | `call`：stdin 一帧 `invoke` → stdout 事件帧 + 一帧 `result` → 退出（JSONL） | core 调用插件（W3-20/W3-65） |
| **工具** | `manifest.tools[]` 声明的命令 | **普通 CLI**：`tool ... --command <id> -- 参数...` → stdout 单个 JSON → 退出码 | agent / 用户 / 宿主（W3-96） |

- **工具 CLI 必须能被普通用户/agent 直接用一般命令行方式调试与使用**（不要求走 HTTP）。
- 工具 CLI 也受 manifest `params` 约束；参数名即开关名。
- 早期把工具做成「既有 `capabilities.control` 方法的别名、只走 `call`」的形态（W3-66/67）已废止；
  `exec{kind:rpc|cli|http|doc}` 与 `method` 字段不再存在。

---

## 1. CLI 形态（W3-96 定案）

```
<plugin>[.exe] tool [ww3 标准开关] --command <tool-id> -- [工具参数开关...]
```

- `tool` 是契约命令（§2.3 `PLUGIN_CLI.md`）：manifest 声明了 `tools[]` 的插件必须实现它。
- `--command <tool-id>` 必填，值为 `manifest.tools[].id`（也等于 HTTP 路径里的 `<tool>`）。
- **`--` 是强制分隔符**：
  - `--` 之前：`tool` 层的 ww3 标准开关（`--data`/`--auth`/`--config`/`--proxy`/`--base-url`/
    `--timeout`/`--trace`/`--help`/`--version`）与 `--command`；
  - `--` 之后：该工具的自定义参数，**只由该工具的 `params` 约束**。
- 因此工具参数可以合法地叫 `--config`、`--auth`、`--data`、`--timeout` 等，不与标准开关冲突
  （它们在 `--` 之后）。
- `--help`：`exe tool --help` 列出全部工具（id + description）；
  `exe tool --command <id> --help`（`--help` 位于 `--` 之前）显示该工具的参数手册。
  **手册与 manifest 同源**：参数名/类型/必填/默认值/文件语义都从 `manifest.tools[].params` 渲染，
  不允许手写一份会漂移的帮助。

### 1.1 参数 → 开关

参数名即开关名（拼成 `--<参数名>`）；参数名约束 `^[a-z][a-z0-9_-]*$`（允许下划线，给 `conversation_id` 这类既有字段名用）。

| 参数 `type` | CLI 表达（`--` 之后） | 说明 |
|---|---|---|
| `string` | `--name <value>` | 文本值；**没有 `@file` 双解释**，文本就是文本 |
| `integer` / `number` | `--name <数字>` | |
| `boolean` | `--name`（true）/ `--name=false`（false） | |
| `string[]` | 同名开关重复出现，保序，不切逗号 | `--tag a --tag b` |
| `json` | `--name '<json>'` | 任意 JSON 值作为一个参数整体传入 |
| `file` | `--name <本地路径>` | 单个输入文件（HTTP 侧由 multipart 上传落盘后变成路径） |
| `file[]` | `--name <路径> --name <路径>` | 多个输入文件，保序 |
| `output_file` | `--name <路径>` | 输出文件路径，**由 agent-hook 注入**（`<data>/tool_files/<inv>/out/<参数名>`） |
| `output_dir` | `--name <目录>` | 输出目录，**由 agent-hook 创建并注入**（`<data>/tool_files/<inv>/out`） |

- 可选参数未给时：若声明了 `default`，由 **agent-hook 在转换 CLI 参数时补上**（CLI `--` 之后没有
  JSON Schema 的 default 语义，缺省只能由调用方补）；没声明 `default` 则不传。
- 必填参数缺失由插件按 manifest 报错（退出码非 0 + `bad_params`）；agent-hook 在 HTTP 侧也做前置校验。
- `output_file` 与 `output_dir` 互斥且各至多一个，不能声明 `required`，调用方不得传值。
- 所有参数也都接受 `--name=value` 等号写法（`boolean` 只有等号写法才表达 false：`--name=false`）。
- `--` 之后只接受 `--<参数名>` 形式；未知参数 / 缺少值 / 缺必填 / 类型不符 → 参数错误。
- 文件类参数没有 `default`；`enum` 只能用于 `string` / `string[]`。

### 1.2 stdout / stderr / 退出码

- **stdout**：成功时输出**单个合法 JSON 对象**（可带统一信封，见 §5）；不得混入日志。
- **stderr**：日志与诊断。
- **退出码**：`0` 成功；非 0 失败（推荐复用 `WEB_CLI_CONTRACT.md §4.4` 的 8 值语义：
  `2` 用法/参数错误、`3` 鉴权错误、`4`/`5`/`6` 可重试类）。`0` 但 stdout 不是 JSON 数组/对象 → 视为契约错误（agent-hook 回 502 `bad_params`）。
- 插件失败时也可以在 stdout 输出统一信封 `{"ok":false,"code":"<errkind>","error":"..."}`；
  agent-hook 优先采用信封的 `code`（映射同 §4.4 状态码表），否则按退出码映射。
- 退出码 → `code` 的默认映射（agent-hook 实测口径）：`2→bad_params`、`3→auth`、`4→client`、
  `5→truncated`、`6→soft_rate`、`7→not_supported`、其他非 0 → `server`（HTTP 502）。

---

## 2. 事实层：`manifest.tools[]`

```jsonc
{
  "tools": [
    {
      "id": "parse-doc",                   // ^[a-z][a-z0-9-]{1,40}$，插件内唯一；即 --command 的值
      "description": "解析文档并输出结果。", // 必填非空（只要求非空，不做内容规则检查）
      "account_required": false,           // 需要账号时宿主选号并注入 --auth/--config
      "timeout_seconds": 60,              // 0/缺省 = 调用方默认 30s
      "enable_policy": "default_off",     // required | default_on | default_off（缺省 default_off）
      "params": {                         // 可选；ww3 专用紧凑参数表（**不是 JSON Schema**）
        "config-file": { "type": "file", "required": true, "description": "要解析的配置文件" },
        "refs":        { "type": "file[]" },
        "limit":       { "type": "integer", "default": 20 },
        "format":      { "type": "string", "enum": ["md", "txt"] },
        "verbose":     { "type": "boolean", "default": false },
        "out":         { "type": "output_file" }
      }
    }
  ]
}
```

字段级硬约束：

| 字段 | 约束 | 违反后果 |
|---|---|---|
| `id` | 匹配 `^[a-z][a-z0-9-]{1,40}$`；同一插件内唯一 | 拒绝该工具 |
| `description` | 非空白（不做内容规则检查） | 拒绝该工具 |
| `params` | 可选；若给，是 `参数名 -> {type, required?, default?, description?, enum?}` 的扁平表 | 拒绝该工具 |
| `params.<名>.type` | `string`/`integer`/`number`/`boolean`/`string[]`/`json`/`file`/`file[]`/`output_file`/`output_dir` 之一 | 拒绝该工具 |
| `params.<名>.required` | 内联在参数声明里（**不用顶层 `required` 数组**）；`output_file`/`output_dir` 不能为 true | 拒绝该工具 |
| `params.<名>.enum` | 仅 `string`/`string[]` | 拒绝该工具 |
| `params.<名>.default` | 文件类参数不能有；`output_file`/`output_dir` 不能声明（它们不进参数表默认） | 拒绝该工具 |
| `timeout_seconds` | 非负整数 | 拒绝该工具 |
| `enable_policy` | `required` / `default_on` / `default_off`，缺省 `default_off` | 拒绝该工具 |
| `output_file` / `output_dir` | 各至多一个，且不能同时声明 | 拒绝该工具 |

- **`default_enabled`、`method`、`output`、`exec` 子对象均已删除**，不做兼容：出现即不合法。
- `required` 始终启用且不可关闭；`default_on` 默认开可关闭；`default_off` 默认关可开启。
- 工具**不绑定插件分类**：任何插件都能声明（模型服务、拦截器、纯工具插件）。
- 「只有工具、没有对话」的插件只需实现 `manifest` 与 `tool` 命令（以及它声明的工具命令行为）。
- 工具不再要求（也不再有）`capabilities.control` 里的某个方法；`tools[]` 本身是独立清单。

---

## 3. 派发路径（agent-hook → core → 插件 CLI）

```
POST /tools/<plugin>/<tool>
   ↓ agent-hook：校验参数 → multipart 落盘 → 生成输出路径 → 把 params 转成 CLI 参数数组
   ↓ core POST /internal/tool-exec {plugin_id, tool_id, args, channel_id, account_required, timeout_seconds}
   ↓ core：选号（account_required 时）→ 拼 --auth/--config/--proxy → spawn 插件 CLI
插件：<exe> tool [--data D] [--auth A] [--config C] [--proxy P] [--trace T] --command <id> -- <args...>
   ↓ stdout JSON + exit code
agent-hook：解析 JSON → 校验 output_files → 包装响应
```

### 3.1 前置检查（顺序固定，由 agent-hook 在 HTTP 侧先做；core 只做存在性校验）

1. 插件已安装 → 否则 `not_found`（404）
2. 工具已声明 → 否则 `not_found`（404，文案「插件 X 未声明工具 Y」）
3. 有效开关为开（`<data>/agent-tools.json` 的 `"<plugin_id>/<tool_id>"`，缺键回落 `enable_policy`；
   `required` 忽略关闭配置）→ 否则 `not_supported`（403，文案「请在面板里开启」）。
   **未启用的调用也要落台账**（审计对象是调用尝试）。
4. 参数校验违反 `params` 表（未知参数、必填缺失、类型不符、文件参数缺附件）→ `bad_params`（400）
5. `output_file`/`output_dir` 由 agent-hook 注入（调用方无需也无需传值；即便传了也被覆盖）
6. 超时：`timeout_seconds` 优先，缺省 **30s**
7. 调用 core 内部通道执行；**core 不理解工具参数/文件语义**，只负责选号、上下文注入与 spawn

### 3.2 账号与配置注入（`account_required: true`）

- core 用与模型账号相同的选号规则（`channel_id` 可指定；只有一个启用渠道实例时可推断；
  无渠道插件从插件级凭据 `core.plugin_auths` 中选唯一一份，多份时报 `bad_params`「请指定已保存的插件凭据 uid」）。
- 选中的插件侧 UID 作为 `--auth <uid>`、该渠道实例的有效配置 JSON 作为 `--config <json>`、
  core 级备用通道作为 `--proxy <url>`（渠道自己显式配了 proxy 时不重复注入），
  全部放在 **`--` 之前**（标准上下文开关）。
- 调用方不得在工具参数里要求填写凭据/凭据正文；`uid` 与 `config` 不由工具参数表达
  （HTTP body / multipart 里可选 `channel_id` 指定渠道实例）。
- 未声明 `account_required` 的工具不注入 `--auth`/`--config`。

### 3.3 安全边界

- 不提供任何 shell 解释：agent-hook 用 argv 数组直接 spawn，不经 shell；参数作为独立 argv 元素传递。
- HTTP 调用的文件输入只能来自 multipart 上传（见 §4.3），不能给服务器本地路径；本地直接跑 CLI 不受此限。
- 工具默认关闭（`enable_policy=default_off`），需用户在面板人审开启。

---

## 4. HTTP 面（agent-hook；gateway 按 `manifest.http_routes` 原路径反代）

| 端点 | 语义 |
|---|---|
| `GET /tools` | **已启用**工具的目录（JSON 数组，禁用的不可见） |
| `GET /tools/<plugin_id>` | 单插件工具列表 `{plugin_id, tools:[…]}`，只含已启用 |
| `GET /tools/<plugin_id>/<tool_id>` | 工具详情（JSON）：`plugin_id/tool_id/description/params/timeout_seconds/enable_policy/account_required/file_inputs/file_outputs/invoke{method,path,content_type,body,examples[]}` |
| `POST /tools/<plugin_id>/<tool_id>` | 执行（JSON 或 multipart） |
| `GET /tool_downloads/<invocation_id>/out/<rel>` | 下载输出文件（无管理鉴权，靠不可预测的 invocation id） |
| `GET /tools/<plugin_id>/<tool_id>/schema`、`?stream=1`、`/tools/openapi.json` | 明确不做（详情里已有全量参数表）；流式走 `chat.generate` |

### 4.1 JSON 请求

```http
POST /tools/foo/parse-doc
Content-Type: application/json

{"params": {"limit": 20, "config": "xxx"}, "channel_id": "ch1"}
```

### 4.2 multipart 请求（含文件输入时使用）

- 固定 JSON 表单字段 **`params`**（就是参数对象，不再套 `request` 外壳）：
- 可选表单字段 `channel_id`；
- 文件参数：**表单字段名 = 参数名**；`file[]` 重复同名字段上传多个附件：

```bash
curl -sS -X POST http://127.0.0.1:7863/tools/foo/parse-doc \
  -F 'params={"limit":20}' \
  -F 'config-file=@./config.json' \
  -F 'refs=@./a.png' \
  -F 'refs=@./b.png'
```

agent-hook 处理：
1. 按 manifest 识别哪些参数是 `file` / `file[]`；
2. 校验字段存在、数量、必填；
3. 上传文件落盘到 `<data>/tool_files/<invocation_id>/in/<参数名>/<安全文件名>`（按参数分目录；同名再上传加序号前缀，不覆盖）；
4. 把磁盘路径作为 `--<参数名> <路径>` 传给 CLI；
5. 拒绝路径穿越、非法文件名、超限文件（请求体上限 40MiB）；
6. 插件只看到本地路径，不需要知道调用方是 JSON 还是 multipart。
7. JSON 请求里若出现 `file` / `file[]` 参数（或任何调用方提供的本地路径）→ 400 `bad_params`
   （必须改用 multipart 上传；不使用 `$ww3_file_ref` 之类的占位符——该旧占位符已删除）。

### 4.3 输出文件

- agent-hook 在 `<data>/tool_files/<invocation_id>/out/` 下生成：
  - `output_file` 参数 → `<out>/<参数名>`（文件路径，父目录建好）；
  - `output_dir` 参数 → `<out>`（目录本身，建好）。
- 参数作为 `--<参数名> <绝对路径>` 传给 CLI（位于 `--` 之后）。
- **无论 `output_file` 还是 `output_dir`，插件都必须在 stdout JSON 的 `output_files` 中显式列出
  产出的文件**（相对 `<out>` 的路径数组）——agent-hook 不靠列目录猜测。
- agent-hook 校验后转成下载清单（`{path,url,size}`，`url=/tool_downloads/<id>/out/<rel>`）：
  - 路径必须位于本次 invocation 的 `out` 目录内；拒绝绝对路径、`..`、符号链接；
  - 文件必须存在；重复路径报错；
  - 声明了输出参数但 stdout 里 `output_files` 字段缺失 → 契约错误（502 `bad_params`，不按成功处理）；
  声明了 `output_file` 时列表不能为空（「声明了 output_file 但 output_files 为空」）；`output_dir` 允许 `[]`；
  - 进程退出码非 0 → 不发布下载，清理输出目录；
  - 空目录输出允许 `output_files: []`（是否算成功由工具语义决定，但字段必须存在）。
- 每个 invocation 独立目录，并发互不冲突；清理按保留期只删 mtime > 1 天的文件（`/api/tools/storage/clean`）。

### 4.4 响应与错误

统一 JSON 信封：

```json
{
  "ok": true,
  "code": "ok",
  "data": { "插件 stdout JSON 的 data 或原对象": "..." },
  "output_files": [
    { "path": "report.md", "url": "/tool_downloads/<id>/out/report.md", "size": 1234 }
  ]
}
```

- 插件 stdout 若已是统一信封 `{"ok":bool,...}`，agent-hook 原样采用（`ok:true` 时）；
  若只是普通 JSON 对象，包成 `{ok:true, code:"ok", data:<原对象>}`；
  `ok:false` 的信封按 §4.4 映射成 HTTP 错误状态（`code` 优先于退出码）。
- 退出码 0 但 stdout 不是 JSON 对象 → HTTP 502 `bad_params`（「工具 stdout 必须是单个 JSON 对象」）。
- 错误体统一 `{"ok":false,"error":"…","code":"…"}`。
- 状态码映射（`code` 为 errkind 词表）：`not_supported`→501；`bad_params`/`content_blocked`/`model_blocked`/
  `prompt_too_long`/`image_invalid`/`passthrough`→400；`session_dead`/`auth`→401；`soft_rate`/`queued`→429；
  `idle_timeout`→504；其余→502。退出码映射：`2`→400 `bad_params`、`3`→401 `auth`、`4`→400 `client`、
  `5`→502 `truncated`、`6`→429 `soft_rate`、`7`→501 `not_supported`、其他非 0→502 `server`。
  执行超时（core 杀掉进程）→504 `idle_timeout`。
- 鉴权：只受 `hostCheck`（默认仅回环）保护，不引入第三套令牌（W3-69）。

---

## 5. 生成给 LLM 的 few-shot（文件上传/下载）

工具详情 `invoke.examples[]` 由 agent-hook 依据 `params` 的 `file`/`file[]`/`output_file`/`output_dir`
**自动生成**，让 LLM 知道如何调用涉及文件上传的 API：

- 无文件输入：普通 JSON POST 示例；
- 有 `file` / `file[]`：生成 multipart `curl` 示例，固定 `-F 'params={...}'` 与
  `-F '<参数名>=@<本地文件路径>'`（`file[]` 重复同名字段）；
- 有输出参数：示例说明里注明响应含 `output_files` 下载清单，并列出生成清单的字段名；
- 详情同时透出 `file_inputs[]`、`file_outputs[]`（参数名列表）与 `invoke{method,path,content_type,body,examples[],output_files,cli}`
  （`cli` 是可直接照抄的 `<plugin> tool --command ... -- ...` 片段；`body` 仅 JSON 示例有）；
- 插件只在 manifest 声明文件参数能力，**不需要**知道 HTTP multipart 细节。
- `request.prepare` 注入模型工具定义时，`parameters` 由 `params` 转成等价的 JSON Schema
  （文件输入按 `string` 本地路径暴露；`output_file`/`output_dir` 不出现在模型可见 Schema 中）。

---

## 6. 管理面（agent-hook 仪表盘，经 /ext/agent 反代）

| 端点 | 语义 |
|---|---|
| `GET /api/tools` | **全量**工具 + 有效开关（面板视角，与 `/tools` 的“仅启用”不同） |
| `POST /api/tools/config` | `{plugin_id, tool_id, enabled}` → 写 `<data>/agent-tools.json`；`required` 不可关闭 |
| `GET /api/tools/log?days=&limit=` | 调用台账汇总 + `recent[]` |
| `GET /api/tools/storage`、`POST /api/tools/storage/clean` | 工具文件目录占用 / 一键清理（只删 mtime > 1 天） |

- 列表项即 `/tools/<plugin>/<tool>` 的 `ToolView` 视图（含 `tool_id`/`params`/`enabled`/`file_inputs`/`invoke`；
  管理面 `GET /api/tools` 返回**全部**工具，`/tools` 只返回已启用）。
- 调用台账 `<data>/stats/tool@<YYYYMMDD>.jsonl`（每行 fsync）：每次 `POST`（含失败、含未启用）
  落一条；**原样记录 params/result**（不脱敏；文件内容不落盘）；字段含 `ts/plugin_id/tool_id/command/ok/code/
  err_kind/message/params/result/output_files/stderr/time_ms/duration_ms/source`（`command` = 工具 id；
  `time_ms` 为 HTTP 层耗时、`duration_ms` 为插件进程耗时）。

---

## 7. 样板

### 7.1 只有工具的插件（不需实现对话）

```jsonc
{ "id": "acp-bridge", "version": "1.0.0",
  "protocol": {"min": 1, "max": 1},
  "execution": {"control": "call", "conversation": "call", "max_workers": 2},
  "capabilities": {"control": [], "conversation": []},
  "tools": [
    {"id": "run-agent", "description": "把一段任务交给外部 ACP agent 执行并返回结果。",
     "params": {"task": {"type": "string", "required": true}},
     "timeout_seconds": 300}
  ]}
```

它只需实现 `manifest`、`call`（协议壳）、`ping` 与 `tool` 命令；`tool --command run-agent -- --task "..."`
输出单个 JSON 到 stdout。

### 7.2 拦截器插件带工具

假设某个拦截器插件同时带工具：

```jsonc
{ "id": "my-hook",
  "capabilities": {"conversation": ["hook.stream"]},
  "tools": [{"id": "backtest", "description": "用历史日志回放一遍死循环判定。",
             "params": {"file": {"type": "file", "required": true}},
             "enable_policy": "default_off"}]}
```

调用：`my-hook.exe tool --data <data> --command backtest -- --file ./log.txt`。

> 注：官方 `agent-hook`（`manifest.id = agent`）目前**不声明 `tools[]`**——它只是工具总线宿主
> （`/tools/*` 路由与面板），所以 `agent-hook.exe tool` 是未知命令（退 2），属预期。

### 7.3 文件工具（上传 + 输出清单）

```jsonc
{ "id": "document-kit",
  "tools": [{
    "id": "reconcile-expenses", "description": "按规则核对采购报销明细",
    "enable_policy": "default_on",
    "params": {
      "records": {"type": "file[]", "required": true},
      "policy":  {"type": "file",   "required": true},
      "result":  {"type": "output_file"}
    }
  }]
}
```

CLI：`document-kit.exe tool --data <data> --command reconcile-expenses -- --records a.csv --records b.csv --policy p.json --result <out>/result`
stdout：`{"ok":true,"code":"ok","data":{…},"output_files":["result"]}`。

---

## 8. 校验清单（新增/改工具时逐条过）

1. `manifest --out` 的 `tools[]` 逐字段满足 §2 硬约束；**不出现** `method`/`output`/`exec`/`default_enabled`。
2. `exe tool --command <id> --help` 与 manifest `params` 一致（同一数据源渲染）。
3. 直接命令行调用 `exe tool --data <d> --command <id> -- ...` 能成功输出单个 JSON；
   失败时退出码非 0（或 stdout 信封 `ok:false`）。
4. stdout 只有业务 JSON；日志一律走 stderr 与 `<data>/logs/`。
5. `enable_policy` 保持 `default_off`（除非有强理由并在描述说明风险）；`required` 不可关闭。
6. `timeout_seconds` 与真实耗时匹配（生图 12~22s 这类必须显式给）。
7. 声明了 `file`/`file[]` 的参数没有 `default`、没有 `@file` 双解释；插件只从收到的路径读文件。
8. 声明了 `output_file`/`output_dir` 的工具：stdout 必须提供 `output_files`（相对 `<out>` 的路径），
   且只在成功时列出的文件真实存在。
9. 工具运行时不可用（需账号而缺凭据、上游不支持等）回 `not_supported`（退出码 7 或信封 `code:"not_supported"`），
   不要回 `not_found`（`not_found` 留给宿主层的「插件/工具/开关找不到」）。

---

## 9. 已知缺口（诚实清单）

| # | 缺口 | 影响 |
|---|---|---|
| a | `route.candidates` 不按 `HasConversation("chat.generate")` 过滤 | 给"仅工具插件"建了渠道实例后，请求可能被路由到它再失败 |
| b | 工具输出只支持一次性 JSON（stdout 单对象）；无流式输出 | 流式需求走 `chat.generate` / `hook.stream` |
| c | 无独立鉴权/独立 listener | `/tools/*` 只受 `hostCheck`（回环），远程 agent 需用户自带隧道（W3-69 定案） |

---

## 10. 决议与理由（W3-96）

- **推翻 W3-67「工具只有 `method` 一种形态、不做 argv 执行面」**：实测/需求表明那让普通用户无法
  直接用命令行调试插件的工具能力，且工具本就是 `args → stdout` 的一进一出，不应复用为流式设计的
  `call` JSONL 形态。
- **`tool --command <id> -- ...`**：保留「ww3 标准开关层」与「工具自定义参数层」的明确分层，
  用 `--` 隔离，因此工具参数可与全局 `--config`/`--auth` 同名而无需改规则；
  比「所有非标准命令都算工具」更易区分、版本兼容更简单。
- **一个参数只一种语义**：取消 `--config "xxx"` / `--config @file` 双解释与 `@@` 转义；
  文件就是独立的 `file` 参数（典型如 `config` + `config-file` 两个开关）。
- **参数用 ww3 紧凑表而非 JSON Schema**：消费者只有 LLM/宿主/插件，JSON Schema 的
  `string+format:file` 这类两级表达不优雅；改为 `{"type":"file"}`，`required` 内联在参数里。
- **文件输入只走 multipart 上传**：agent 用 `curl -F 'params=...' -F 'name=@file'` 跨主机把文件传给
  agent-hook，落盘后把本机路径转成 `--<参数名> <path>`；插件不知道 HTTP 细节。
  HTTP 侧拒绝调用方直接给服务器本地路径；`$ww3_file_ref` 占位符删除。
- **`output_files` 必须由插件显式输出**（不靠列目录）：单文件/目录输出都由插件列出产物，
  agent-hook 只校验路径合法性与存在性后转下载链接。
- **few-shot 自动生成**：agent-hook 识别全部文件参数并生成 multipart 调用示例，让 LLM 会用文件 API。
- **spawn 归属**：agent-hook 负责参数转换与文件；core 提供通用内部命令通道（`/internal/tool-exec`），
  只做「按 agent-hook 指令选号 + 注入上下文 + spawn 正确的插件 CLI」。
