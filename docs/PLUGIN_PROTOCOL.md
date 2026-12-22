# 插件协议（PLUGIN_PROTOCOL）

> 定义 ww3 插件的**进程生命周期 + JSONL RPC 框架 + 能力声明 + 控制面通用能力**。
> 对话数据面（`chat.generate` 事件/错误/用量归一）见 `IPC_CHAT.md`；二者共享同一底层 RPC。
> W3-12：协议一旦被多仓依赖，改动即版本兼容 + 多插件同步升级。
>
> **需求来源**：① 每个渠道/拦截器要能独立进程、独立演进、独立发版，就不能共享进程内接口；
> ② 内部传输必须是跨语言、可独立测试、能人眼调试的——所以选 **stdio + 一行一 JSON**，
> 而不是 HTTP loopback 或私有二进制协议；③ 插件形态要少到不会选错，所以运行形态收敛为一种。
> **设计取舍**：结构**参考 OpenAI Chat Completions**（下游/上游生态都熟），但**不是** SSE——
> SSE 只是对外 HTTP 的序列化方式；能力分「控制面（一次性调用）/ 会话面（流式）」两分，
> 而不是按渠道分类；错误分类沿用旧版已验证的枚举，让冷却/换号/降级语义可直接迁移。
>
> **本文只写契约**（帧形状、方法名、字段、错误码、协商规则）。参考实现的包名/类型名/函数名
> **都不是契约**，JSON Schema 与样例才是可与实现对照的资产。

---

## 1. 角色与能力两分

| 角色 | 进程 | 承载能力 |
|---|---|---|
| 控制面 | **一次性调用**（`call` 子命令，一调用一进程） | 不绑定对话的通用能力：`models.list`、`auth.*`、`accounts.*`、`credits.*`、`config.*`、`health.check`、`ping` |
| 会话面 | **一次性调用**（一请求一进程） | 流式对话：`chat.generate`（契约见 IPC_CHAT.md） |

> **W3-20/W3-65**：渠道与拦截器插件**都不常驻**。控制面与会话面都是「一次调用一个进程」，
> 用完即回收；**只有 `call` 一种运行形态**（早期的 `stdio` 常连形态已删除——它只服务测试/调试，
> 且名字与 core 自身的 `ipc` 形态混淆）。双向流（`hook.stream`）不需要常连：
> 一个 `call` 进程内即可先收事件、再回灌 push 帧。

- **多轮不绑进程（W3-03）**：同一对话的多轮各自启动独立 Worker，**不维护 conversation_id ↔ worker/PID 映射**；需要跨请求状态（如 billion-context）用显式 `conversation_id` + 独立持久化，插件自行维护与上游 session 映射。
- **控制面与会话面用同一 JSONL RPC 基础协议**，仅能力集不同（W3-12 §5）；两者在插件内注册到**同一份方法表**（见 §3.1.2）。
- stdout 只输出协议消息，**stderr 专用于日志**。
- 进程启动/监督/回收由 **core 的统一运行时管理器**负责（W3-13 边界 A）；ww3-gateway 只经归一化 IPC 与 core/拦截器通信，不直接调渠道。

---

## 2. JSONL RPC 基础框架

每行一个 JSON 对象 + `\n`。两条消息类型：

### 2.1 invoke（调用方 → 被调方）
```
{ "v":1, "id":"<req-id>", "op":"invoke", "method":"<method>", "params":{...} }
```

### 2.2 event / 响应（被调方 → 调用方）
- 增量事件：
```
{ "v":1, "id":"<req-id>", "op":"event", "event":"<name>", ...事件字段 }
```
- 正常/异常终结（一条唯一）：
```
{ "v":1, "id":"<req-id>", "op":"result", "ok":true, "result":{...} }
{ "v":1, "id":"<req-id>", "op":"result", "ok":false, "error":{"kind","scope","message","retryable","cause"} }
```
> 二进制/大载荷走 base64 放进字段，或回调地址另传；第一条原则是**一行一 JSON、保持流的可调试性**。

通用机制：

| 机制 | 说明 |
|---|---|
| 请求关联 | 唯一 `id`（调用方生成）贯穿 invoke 与所有 event/result |
| 并发在途 | 被调方按 `id` 关联多个并发请求 |
| 取消 | **靠关闭 stdin / 杀进程**：`call` 形态下调用方取消即关闭子进程 stdin（插件读到 EOF 收尾），超宽限期强杀；**没有**单独在线的 `request.cancel` 帧——一调用一进程，进程本身就是取消单位。详见 IPC_CHAT §6 |
| 超时 | 连接/认证/首 token/整体/空闲 五类区分（见 IPC_CHAT §6） |
| 背压 | stdout 写阻塞天然背压；不缓冲整段 |
| 子进程异常退出 | core 监督并回收，按能力恢复策略处理 |
| 健康检查 | `health.check`（见 §5） |

---

## 3. 能力声明（manifest / capabilities）

### 3.1 元数据 manifest
插件元数据声明执行模式与能力集。

> **插槽制（无 kind 分类）**：插件**没有 `kind` 字段**。插件身份 = 它注册的能力
> （`capabilities` + `ui` + `tools`），可以同时是拦截器、模型服务、工具、UI 面板的任意组合。
> 宿主侧把这些「插入点」叫**插槽/slot**，插件侧对应的声明叫**能力**；对应关系：
>
> | 插槽（宿主） | 能力声明（插件） |
> |---|---|---|
> | `model` | `capabilities.conversation: chat.generate` / `capabilities.control: systemone.decide`·`images.generate` |
> | `hook` | `capabilities.conversation: hook.stream`·`request.prepare` |
> | `dashboard` | `ui.main`（主面板标签） |
> | `settings` | `ui.settings`（设置面板标签） |
> | `tool` | `tools[]` |

```
{
  "id": "custom-api", "name": "自定义模型", "version": "1.0.0",
  "default_channels": [             // 预置渠道实例的插件声明；不承载渠道的插件不声明
    {"id":"workbuddy","name":"WorkBuddy 国内版"}
    // 匿名可用性（可选，见 §3.1.1.1）：anonymous；插件凭据能力由 auth.* 声明
  ],
  "multi_channels": false,           // true = 实例由用户自建、可任意多个（W3-44）
  "protocol": { "min": 1, "max": 1 },
  "execution": {
    "control": "call",               // 只能 "call"（W3-65；留空也视同 call）
    "conversation": "call",          // 只能 "call"
    "max_workers": 4                 // 调用方并发上限提示（0=不限）
  },
  "capabilities": {
    "control": ["models.list","auth.begin","accounts.list","credits.get","config.get","config.set"],
    "conversation": ["chat.generate"]
  },
  "ui": {                           // 可选：Web 面板入口（UI 平台化）
    "main": [                       // 主面板标签（0~N）
      {"id":"home", "title":"我的插件", "entry":"index.html"}
    ],
    "settings": [                   // 设置面板标签（0~N）
      {"id":"options", "title":"插件设置", "entry":"settings.html"}
    ]
  }
}
```

#### UI slot（`ui` 字段，UI 平台化）

`ui` 可选；缺省（或 `main`/`settings` 均空）表示插件无自定义 Web 界面，gateway 不为其启动
`serve` 进程、不挂 `/ext/<id>/*` 路由。声明至少一个 slot 的插件**必须实现 `serve` 命令**。

- `main` / `settings` 各是 0~N 个 slot 数组；slot 的 `id` 在同一插件的同一位置唯一，
  `title` 是纯文本标签（非 HTML），`entry` 是插件 HTTP 根下的**纯相对路径**（可含子目录，
  如 `ui/index.html`），不带协议/前导 `/`/反斜杠/`?`/`#`/路径穿越段（`..`、`.`、空段）。
- 宿主（gateway）为每个 slot 生成一个标签：主面板标签顺序为 core(4) → gateway(1) →
  extensions（按插件 ID 字典序，同插件多 slot 保持声明序）；设置面板顺序为 gateway(1) →
  core(1) → extensions。点击标签时，扩展 slot 的 iframe 地址为 `/ext/<id>/<entry>`。
- **资源自包含**：页面内引用的 CSS/JS/font 等一律用**相对文档路径**（如 `index.html` 位于
  `ui/` 下引用 `../assets/x.js`）。**禁止根绝对路径**（`/assets/x.js`）——gateway 反代会剥前缀，
  根绝对路径会落到宿主而非插件，直连调试时能显示、集成后必出错。这是插件作者的责任，
  core 无法从反代侧侦测或修复。公网 CDN 可用，但离线可用性由插件自行保证。
- 插件页面可直接打开调试：`serve` 独立运行时，`http://127.0.0.1:<port>/<entry>` 应可浏览；
  同一个 serve 进程承载该插件的全部 main/settings slot（及插件自有 HTTP 页面/API）。

### 3.1.1 渠道实例的两种来源（`default_channels` / `multi_channels`）

承载渠道实例（声明了 `chat.generate` 能力）的插件，其实例来源只有两种，**必须至少声明其一**
（准入测试 `manifest.default_channels` 断言）：

| 声明 | 含义 | 例子 |
|---|---|---|
| `default_channels: [{id,name,config}]` | 插件**预置**固定实例，core 安装时幂等补建 | workbuddy 双区、qoder 三区、traework 双变体 |
| `multi_channels: true` | 实例**由用户在面板自建**、可任意多个；插件不预置（空配置占位渠道只会显示成「不可用」） | custom-api（旧版「自定义模型」） |

JSON 键 `multi_channels`（布尔，可省略）。两者可同时声明：预置项照常补建，面板另给「实例列表」入口供用户追加。

`default_channels` 每项的形状是 `{id, name, config, anonymous}`（后者可省略，见 §3.1.1.1）。`id` 是渠道实例 ID，同时**就是模型命名空间前缀**（路由第①级按 `<id>/` 命中，W3-24/W3-44）；同一插件可声明多条默认渠道（如不同地区），每条归属于同一个插件 ID，可分别配置、启停、绑定多个账号。账号身份与渠道实例分别管理，不能因多渠道而合并账号或覆盖其凭据。

安装时仅对**尚不存在的**渠道实例按声明创建默认记录；已有同 ID 渠道（包括用户改过的配置、名称、启停状态及账号）不可被 manifest 覆盖。更新、回滚不重置用户配置。`default_channels` 省略且 `multi_channels` 为假表示不自动创建渠道，仍可由用户手工添加实例；hook 不使用这两个字段。`config` 是初始配置，不是密钥发放机制：缺少必填项的默认渠道只是待配置占位，须按 `config.schema` 填写并验证后才可使用，不可因安装成功就视为可用。

用户自建实例的 ID 约束（core `checkChannelID`）：字母开头、字母/数字/`_`/`-`、首尾不为 `-`、长度 1~32；不得等于 `test`/`detail`/`models_refresh_all`（路由保留字）、不得与已有渠道或任何已安装渠道插件声明的 `default_channels[].id` 同名（否则会把内建渠道的模型前缀抢走）。

卸载只移除插件安装树中的二进制；core 保存的渠道实例配置、启停状态和账号记录、共享 `data/` 下的凭据/统计/日志均保留（W3-58：数据与安装树彻底分离）。插件缺席期间这些渠道不可调用；重装同一插件 ID 后恢复原有渠道及凭据，且只补建不存在的默认渠道。明确删除渠道/账号及凭据应走独立的用户操作，不是卸载的副作用。官方 `custom-api` 声明 `multi_channels: true` 且不带 `default_channels`：Provider（渠道标识 + `base_url` + `api_key`）全部由用户在面板「自定义模型」列表增删改，与旧版行为一致；`base_url`/`api_key` 缺失时该实例不可调用。

#### 3.1.1.1 渠道匿名可用性与插件凭据（W3-87 后续修正）

`default_channels[].anonymous` 只说明**该模型渠道实例不带凭据也可调用**；不表示模型免费，也不控制插件是否允许添加凭据。存量 `free:true` 在读取时折算成匿名可用，旧字段不再用于新插件。`multi_channels` 是**渠道实例由用户自建**的布尔声明，当前 `custom-api` 使用它；它不是插件类型，也不代表认证能力。

凭据属于**插件**，不是渠道。声明 `auth.methods` / `auth.begin` 的插件可以提供通用授权入口，即使没有 `default_channels`、`multi_channels` 或 `chat.generate`（例如仅提供网页搜索工具的插件）。`HasChannels()` 只能用于创建模型渠道实例，**不得用于决定是否可以添加凭据**。`auth.begin` 可选传渠道实例作为上下文；不传时凭据按插件 ID 与插件侧凭据标识管理，不向模型账号池伪造渠道。工具调用可选择插件凭据标识，凭据明文仍由插件保管。渠道配置表单与插件认证向导是两条正交入口。

现有渠道账号与模型选号仍沿用渠道归属；纯工具插件不必为认证创建虚拟渠道。

### 3.1.2 运行形态（W3-20 / W3-65）

| `execution` 取值 | 语义 | 谁用 |
|---|---|---|
| `call` | **唯一形态**：stdin 读一条 `invoke` → 逐帧写事件 + 一条 `result` → **进程退出** | 所有插件（控制面与会话面都是） |
| `stdio` | **已删除**（W3-65） | — |

- 只有**一份方法表**与**一个出口**，因此**不存在捷径**，也不会有
  「某个形态能跑、另一个形态跑不通」那类分歧。
- `call` **必须逐帧发事件**（不能只发 result）：攒起来等于把流式退化成一次性，
  下游网关的首字延迟会等于整段生成时长（W3-49 实测 197ms → 1286ms）。
- 插件**禁止常驻**：`call` 进程由调用方（core）拉起，结束即回收；写完 result 仍不退出会被调用方强杀（宽限默认 5s）。
- 拦截器**也是一请求（一流）一进程**（W3-25/W3-49）：双向流在同一 `call` 进程内完成，
  不需要常连；实测拉起耗时 ≈7ms 且与上游请求并行、不在关键路径上。
- 调用方必须做两件事补偿启动成本：**每插件并发上限**（`max_workers`，未声明默认 4）与**批量串行化 + 间隔**（默认 200ms）；不得假定目标机器能毫秒级起进程。

### 3.2 能力分层（W3-12 / §3）
- **核心必选**（针对**提供模型的插件**）：`chat.generate`，且必须同时提供 `models.list`（客户端靠它发现模型）。
  > 「必选」说的是「只要你注册 model 插槽，这两个就都得有」；**不提供模型服务的插件不必声明它们**——
  > 只有 hook / 只有 tools / 只有 UI 的插件都是正当的（W3-71 插槽制）。
- **可选**：`auth.*` / `accounts.*` / `credits.*` / `config.*` / `stats.get`。
- **可选业务能力（W3-30）**：`systemone.decide`（结构化决策）/ `images.generate`（生图，含 0~N 参考图）——非流式一次性调用，归控制面，见 §5.8。
- 能力为稳定机器可读标识；未声明不调用。

### 3.3 协议版本协商
- `initialize` 时交换 `protocol.min/max`；双方选交集。协议演进走 W3-12 版本兼容协商，改动须多仓同步，不得破坏已发布插件。

---

## 4. 生命周期

```
initialize → capabilities.list → health.check → (业务)… → shutdown
```

1. **`initialize`**（invoke）：交换版本/能力/插件 ID；确认兼容区间。
2. **`capabilities.list`**：返回按角色（control/conversation）分组的支持方法清单。
3. **`health.check`**：报存活与就绪（见 §5）。
4. **业务调用**：渠道与拦截器插件都是每次调用（拦截器是一段流）起一个 `call` 进程，结束即回收（见 §3.1.2）。
5. **`shutdown`**：优雅退出（关闭端口/持久化）。

不把插件 ID/版本/协议版本写死，由元数据提供并校验。

---

## 5. 通用能力（控制面）

### 5.1 `ping` / `health.check`
```
ping => "pong"
health.check => { "state":"ok|degraded|down", "details":{...} }
```

### 5.2 `models.list`
模型发现；可选能力探测：`context` / `price` / `capability` 均允许 `null`（勿臆造）。

```
=> { "models":[
  {"id":"<channel>/<upstream>","name":"...","context":null,"input_price":null,"output_price":null,
   "capabilities":{"tools":true},
   "efforts":["low","medium","high"],"default_effort":"medium","can_disable_thinking":false}
] }
```
模型命名空间沿用旧版（`PublicModelID`/`UpstreamModelOf`，见 IPC_CHAT §2.1、AGENTS §7.3）。尺寸单位 token（1000=1k）。

#### 5.2.0 思考档位三字段（W3-32，迁移旧版模型元数据）

| 字段 | 类型 | 语义 |
|---|---|---|
| `efforts` | `[]string` | 上游目录**显式声明**的可选档位枚举（wire 值原样）。`nil` = 上游未声明，消费方**不得编造**；空切片 = 上游明确声明不支持任何档位 |
| `default_effort` | `string` | 上游声明的默认档位。**必须落在 `efforts` 内**，否则视为未声明（留空） |
| `can_disable_thinking` | `*bool` | 思考能否真正关闭。三态：`nil` = 未声明；`false` = **假关**（关掉照样思考照样计费）或强制思考 |

**跨渠道唯一通用值只有 `off`**（关思考）；其余枚举（`auto`/`on`/`low`/`medium`/`high`/`xhigh`/`tiered`…）
由各渠道自定，以本字段为权威。会话面的入参字段是 `chat.generate` 的 `reasoning_effort`
（`thinking: bool` 仅为兼容保留）。

**语义是 hint 级**：`off` 不保证上游不思考，`on|high` 不保证上游一定返回 CoT。
插件**不得因为收到 `off` 就不发 `reasoning` 事件**，也**不得因为收到 `on` 就伪造 `reasoning` 事件**——
一切以上游实际返回为准（R36/W3-10 不得伪造内容）。

清洗口径：去空白、去重保序、丢空串；全部无效时视为**未声明**（`null`），不是空数组。
对齐 Buddy2api v2.1.11 的「never invent effort lists」原则。

**下游透传**：core `GET /api/channels/{id}/models/detail`（对象数组，含档位）与
`GET /api/fees`（`models[].efforts`/`default_effort`/`can_disable_thinking`）、
gateway `GET /v1/models`（`reasoning{supported_efforts,default_effort,can_disable_thinking,mandatory}`
+ `supports_reasoning` + `supported_parameters:["reasoning","reasoning_effort"]`，
与旧版 `buildModelEntry` 同形）。上游未声明档位时**整个 reasoning 对象与 supports_reasoning 都不出现**。

> 已知无档位数据的渠道（`qoder`/`workbuddy`/`cline`/`codearts`/`oczen`/`kilo`/`monkeycode`/
> `officeace`/`traework`/`qwenwork`/`raccoon`/`glm`）：上游目录不返回档位枚举，旧版也没有，故无迁移项。

#### 5.2.1 `chat.generate` 的账号下发（多账号渠道必须）

`GenerateRequest` 新增两个字段（向后兼容，旧插件忽略即可）：

| 字段 | 方向 | 说明 |
|---|---|---|
| `account_uid` | core → 插件 | core 已按账号池选定的**逻辑账号**（插件侧原始 uid）。多账号渠道（如 workbuddy 双区）必须用它的凭据发请求，**不得自行换号**（§9 红线） |
| `channel_config` | core → 插件 | 该渠道实例的配置（endpoint/region/代理等）。**不含任何凭据** |

约定：
- **`proxy` 是建议性的“备用通道”，不是“全局代理”**（本节最重要的一句）：
  - 用户在 core 侧配置并启用备用通道（`proxy` + `proxy_enabled`）时，core 会在**每一处**向插件下发的配置里带上 `proxy` 键（会话面 `channel_config` 与控制面 `params.config` 均然，W3-73）。渠道自己显式配置了 `proxy` 时以渠道为准，空串视为未设置。
  - **它只代表“用户提供并启用了备用出口”，用不用、怎么用由插件自己决定。** core 不代做任何出站决策——插件进程自己发起上游请求，core 根本控制不了它的 TCP 连接，也无法替它切换出口。
  - 因此**推荐实现：优先直连，直连失败（连不上）时才改用 `proxy` 重放一次**，而不是把 `proxy` 无条件套到 Transport 上。不支持代理的插件直接忽略该键（合法）。
- **为什么不要无条件走代理**（实测依据，供插件作者权衡）：代理对国内渠道往往**比直连慢得多**。同一份 491KB 真实请求体、同账号同模型，只改出口：直连 **2541ms** vs 经代理 **21736ms**（慢 8.5 倍）。根因是代理上行极慢（实测上传 100KB 要 5.1~10.8s，约 10~20KB/s），而对话请求体常 500~700KB。反之，某些海外上游直连恒不可达（拨号阶段就无响应，直到超时），必须走代理。这两种情形只能靠“先试直连、失败再换备用通道”同时满足。
- **学习结果必须由插件自己落盘缓存**（一请求一进程的现实约束）：插件是**一请求一进程**（W3-20），所以“这个上游直连不通”的结论必须在**插件自己的数据目录**里持久化（如 `<data>/cache/netfallback.json`，目录自定），否则每轮对话（= 每个新进程）都要重新白撞一次拨号超时，把“备用通道”变成事实上的“每次都先浪费十几秒”。缓存的有效期、粒度（按上游主机/按模型）与作废条件（建议 `proxy` 地址一变就整体作废）都由插件自己定义。
- **绝不能重放的情形**：只允许在“请求肯定没有到达应用层”的失败上用备用通道重放——拨号失败/连接被拒/本机不可达/DNS 解析失败/拨号超时/TLS 握手失败。一旦上游已经开始回包（HTTP 状态行或任何流式帧已交给上层）、或连接已建立后被对端断开（RST/EOF），重放会造出重复生成或重复计费，**不得重放**（呼应 §9“已发出部分响应后不得透明重放整段生成”）。
- **关闭语义**：`proxy` 缺省或空串、或 `proxy_enabled=false` ⇒ 用户未提供备用通道，插件按纯直连处理。
- 单账号的 API Key 渠道可忽略 `account_uid`（凭据就在 `channel_config` 里）。
- 凭据本体永远由插件的私有凭据目录持有（`<data>/auths/`，格式与命名见 `PLUGIN_CLI.md §5.1`，W3-21 起与旧版 `wild-work.exe` 的 `auths/` 可互换），不经 IPC（W3-07）。
- 插件上报账号时带 `{uid, region, auth_file, prefixes?, status?}`：
  - `auth_file` 是凭据标识（`<data>/auths/<auth_file>.json` 去后缀），**core 拿它当账号主键与 `account_uid`**；缺省时退回 `uid`。
  - `prefixes` 是该账号可服务的模型命名空间前缀，属于**展示/多账号择号**用的元数据。
  - `status` 是插件侧看到的账号状态（`ok`/`cooling`/`session_dead`）。

  > **`prefixes`/`status` 不入 core 账号表**：路由的第 ④ 级（命名空间前缀反查）依据的是**渠道已刷新的模型清单**，不是账号上报的 `prefixes`（AGENTS W3-24、§2-AX）。因此这两个字段前端看不到，core 也不据此选号——插件可以报（便于人眼核对），但**不要寄望它们影响路由**。

#### 5.2.2 `stream_options.include_usage` 的注入口径（W3-33）

旧版是在**拼上游 body 的那一处**集中注入 `stream_options={include_usage:true}`（仅当客户端未显式带，决议 D7）。
ww3 分层后，"拼上游 body"这个动作整体归**渠道插件**，因此这条注入也归插件，不是 core 归一化层的职责：

- **插件的义务**：拼上游 body 时，若 `stream_options` 键**不存在**则补 `{include_usage:true}`；
  客户端**显式给了**（哪怕 `include_usage:false`）就一律不覆盖（D7）。
- **适用范围**：只对 OpenAI Chat Completions 形状的上游有意义。Anthropic Messages（minimax/zcode）、
  OpenAI Responses（codearts 部分面）、原生信封（gemini v1internal、qoder 嵌套 SSE）、
  **网页私有接口（glm/goose/workbuddy/qwenwork/traework/raccoon/loomy 等）不需要也不应注入**——
  上游不认这个字段，注了反而改请求体形状（部分上游对 body 做签名/指纹校验）。
- **core 不做这件事**：`GenerateRequest` 里没有 wire 层的 `stream_options`，只有归一化字段。
- **gateway 最后一道闸**：若客户端显式 `stream_options.include_usage=false`，而插件又上报了
  `usage` 事件，gateway 会在写 SSE 时丢掉该帧——保证下游语义正确。上游用量仍照常入账。
- **统一统计来源（W3-34）**：插件只能上报上游事实，不得自己估算。token 字段若上游提供则标记对应
  `*_reported=true`（明确 0 也算实报）；未提供则省略/保持 unknown。core 会在成功请求收口时对缺失维度
  粗估并标记 `*_estimated=true`，且只向下游发送一帧 finalized usage。缓存命中/写入永不估算。

### 5.3 `auth.*`（登录，声明式）

> **本节由 W3-19 重构**：登录差异压成 **6 种范式**（Type），core 只认范式、不认渠道。
> 13 个旧渠道各属哪种范式的映射表见 `docs/AUTH_FLOW.md`；
> 旧版五类名（`form` / `browser_callback` / `cdp_browser` / `credential_import` / `device_code`）
> 需被容忍并归一（等价于本节的 `form` / `loopback_callback` / `cdp_capture` / `credential_import` / `device_poll`）。

| Type（范式） | 含义 | 浏览器回调 | 本地端口 | 跨机 | 旧版渠道 |
|---|---|---|---|---|---|
| `device_poll` | 插件向自己上游申请 state/device_code 并**自行轮询** | 无 | 无 | 天然通 | workbuddy、qoder 系、zcode、minimax |
| `loopback_callback` | 插件监听 `127.0.0.1:<port>` 收 code 换 token | 有 | 有（动态端口） | 需粘贴兜底 | traework、codearts、lobsterai、qwenwork、gemini |
| `cdp_capture` | 插件拉起独立 profile 浏览器读 Cookie | 无 | CDP 调试口 | 同机 | raccoon（glm 早期路径已废弃，现走 `form` 粘贴） |
| `form` | 用户表单输入（API Key / Cookie） | 无 | 无 | 天然通 | custom、cline、glm 手工路径 |
| `credential_import` | 从本机官方客户端导入凭据 | 无 | 无 | 同机 | monkeycode |
| `none` | 无需登录（匿名/免费池） | 无 | 无 | — | oczen、kilo |

**core 侧的三个判据全部来自 Type，不得在 gateway/前端再判一次**：
- `Type.NeedsPoll()` → 是否起 `auth.status` 循环；
- `Type.NeedsBrowser()` → 是否把 `auth_url` 交给用户浏览器；
- `Type.CanPasteCallback()` → 是否暴露「粘贴回调 URL」输入框（仅 `loopback_callback`）。

| 方法 | 说明 |
|---|---|
| `auth.methods` | 返回 `MethodsResult{region, methods[], note}`；一个插件可声明多种方式（同一渠道可同时给 device_poll + credential_import），`Method{ID,Type,Label,Description,Fields,Region,Default}`。`Fields` 是 JSON Schema 子集，前端复用 `schemaForm()` 渲染 |
| （能力声明） | 需在 manifest `capabilities.control` 里声明 `auth.methods/auth.begin/auth.status/auth.finish/auth.cancel`；core 按能力决定是否给前端显示「登录」按钮（未声明则前端不显示、core 返回可读提示） |
| `auth.begin` | `BeginRequest{method,region,values,account_uid}` → `BeginResult{flow_id,type,auth_url,user_code,verification_uri,callback_url,debug_port,prompt,expires_at,can_paste_callback,next_poll_ms,fields}`；空字段省略，**不臆造**。`fields`（JSON Schema 子集，与 `auth.methods` 的 `Method.Fields` 同形）是 `type=form` 流程的**必备项**：没有它前端渲染不出输入框、用户无处提交。插件不回时 core 会从 `auth.methods` 的同名方法补齐（core 只搬运，不发明字段）。`values` 允许为空（先 begin 拿 flow_id，再填表走 `auth.finish`），也允许一次带齐（脚本一步完成）。 |
| `auth.status` | `StatusRequest{flow_id}` → `StatusResult{state,hint,next_poll_ms,account,error,events[]}`；`state` 取 `pending/waiting_user/waiting_callback/waiting_input/success/failed/expired/cancelled`，`State.Terminal()` 判定终态 |
| `auth.finish` | `FinishRequest{flow_id,callback_url,values}`：手工粘贴回调 URL 或补充表单输入，与自动回调走**同一条**兑换路径（R101 的唯一通用兜底） |
| `auth.cancel` | `CancelRequest{flow_id}`：关监听器、清理临时 profile、作废 state |

硬约束：
- **凭据绝不过 IPC**：插件在 `auth.status` 只上报 `Account{uid,nickname,region,expires_at,credits}` 事实，
  token 由插件写入**自己**的私有凭据目录（`<data>/auths/`，见 `PLUGIN_CLI.md §5.1`），core 不持有、不落盘、不打印（W3-07 零 token 落盘）。
- **流程归插件，编排归 core**：插件只管一次 flow（起监听/轮询/换 token/落盘），core 只管「起不起轮询、终态回收、账号入库」。
- **一插件可多账号**：`flow_id` 与账号无绑定关系；成功后的 `account.uid` 才是账号身份。

各范式的上游事实与关键坑见 `AUTH_FLOW.md §3`。无论用哪种范式：**凭据不得写工作目录/日志/临时文件**（零 token 落盘，W3-07）。

### 5.4 `accounts.*`
一个插件可管多个账号（进程≠账号≠session）。

| 方法 | 说明 |
|---|---|
| `accounts.list` | 返回 `{accounts:[…]}`。每个账号的契约字段：`uid`/`nickname`/`expires_at`/`auth_file`/`login_kind`/`credits`/`unit`/`channel_id`/`region`（`auth_file` 缺省退 `uid`）；`prefixes`/`status` 可报但**core 不消费**（见 §5.2.1） |
| `accounts.refresh` | 对指定账号刷新凭据 |
| `accounts.remove` | 移除指定账号（**插件侧可选声明，但 core 当前从不调用**，见下注） |

> 注：`accounts.remove` 是**插件侧可选声明**，但 core 当前**从不调用**它（面板删账号只从 core
> 配置与账号池移除，**不动插件磁盘上的凭据**，避免误删不可恢复的凭据）。要真删凭据目前只能手工删
> `<data>/auths/<auth_file>.json`。详见 `docs/Wild-Work特性列表.md §3.1`。

### 5.5 `credits.*`
余额/额度查询（旧版 `ResourceItem` 语义，见 IPC_CHAT §5 / AGENTS §7.3）。

```
credits.get => { "balance":<num|null>, "unit":"credits|token", "items":[ {"name","total","used","remain","unit","usable","info_only","key","expire_at"} ] }
```
- `null` = 上游未提供，≠ 0。
- `expire_at`：`YYYY-MM-DD` 墙钟日全天有效 or RFC3339；空串=未下发。
- `key`：稳定 ID 供 core `stat` 记账差分对账（W3-40 术语统一，旧版叫 ledger）；无 ID 留空退 `name` 伪键。
- `usable`：区分专用池（如 traework ep=1 官方专用 vs ep=0 本工具）；`info_only`：只展示不参与算术（同时置 usable=true）。

> `credits.history`（积分明细）与 `rewards.list` 早期被提议但未实现；积分流水由 core 从 `credits.get` 快照差分推导。奖励领取现在统一使用 `rewards.claim`；尚未迁移的插件声明 `accounts.checkin` 时，core 过渡调用旧名。两者仅名称不同，批次语义不变。

### 5.6 `stats.get`（插件自记统计，W3-22）

```
stats.get(params: {days, config}) => stat.Summary
```
插件把 `<data>/stats/plugin@<id>@<day>.jsonl` 的流水按 `days` 聚合返回；core 合并成
`/core/stats/channels`。**只统计 `kind=chat`**；未上报的 token 记 `-1`（不进分母）。
口径硬约束（`null` ≠ 0、`cached_reported` 区分真 0 与没说）见 `PLUGIN_CLI.md §6`。
**统计只用于展示，不参与调度**（调度靠 core 的实时状态机与冷却）。

### 5.7 `config.*`（渠道专属配置 JSON Schema）
```
config.schema => 配置项的 JSON Schema（Dashboard 自动生成表单）
config.get     => 当前配置
config.set     => 保存配置
```
通用字段（endpoint/代理/超时）统一，专属字段由插件定义（W3-06）。

### 5.8 可选业务能力（W3-30）：`systemone.decide` / `images.generate`

> W3-30 把「非对话、非流式、一次性」的渠道业务能力收进同一套约定，先落两个：
> `systemone.decide`（结构化决策，OpenCode Zen Jev）与 `images.generate`（生图，含 0~N 参考图，
> 统一旧版 generations/edits 两个端点）。需求来源：旧版即有 `/v1/systemone` 与 `/v1/images/*` 两个
> 非流式端点（决议 R106），ww3 把它们上升为语言无关的标准可选契约。
> CLI 命令形状见 `PLUGIN_CLI.md §2.1`；不支持的渠道插件回 `not_supported` 即可（下表）。
> 语言无关定义：`protocol/schema/params.{systemone.decide,images.generate}.json` 与
> `result.{systemone.decide,images.generate}.json`，样例 `protocol/test/samples/abilities/`。

**归面**：两者归**控制面**（manifest `capabilities.control` + `execution.control="call"`）——语义就是
「一调用一进程、只写一帧 result、无事件流」。术语澄清：ww3 的「控制面」= **所有非流式一次性调用的集合**
（models/auth/accounts/credits/config + 本节的生图/决策），不是「只管元数据」；
会话面仍是唯一的流式对话契约（`chat.generate` / `hook.stream`）。

共同约定（两个能力都适用）：

| 约定 | 说明 |
|---|---|
| 不发事件帧 | §3.1.2「`call` 也必须发事件」只约束**流式**方法；本节方法只写一帧 result |
| 能力声明为准 | manifest `capabilities.control` 未声明 → core 不调用、前端不显示入口并回可读提示 |
| 不支持的姿势 | 方法**仍注册**；被调到时回 `kind="not_supported"`、`scope="channel"`（参考实现里可用一行「注册不支持兼容句柄」把这件事写完，不必手拼返回体；落地清单见 AGENTS §2-AB）。存量插件未补的由框架自动回 `not_found`，对 core 二者等价（不冷却、不换号） |
| 账号与配置 | params 用控制面惯例 `config`（渠道配置，**不含凭据**，W3-07）+ 可选 `uid`（凭据标识=RemoteUID）；**不是**会话面的 `channel_config`（AGENTS 陷阱 20） |
| 不参与轮转 | 不进 `models.list`、不进 ModelFallback/降级链、不做请求内换号（同步长操作轮转代价高，旧版 `runGLM` 同结论）；但 `session_dead`/`soft_rate` 照常写冷却 |
| 长超时 | 生图是 10~30s 级同步长调用，core 侧必须用对话级超时（`ChatTimeout=300s` 量级）而非控制面 `DefaultTimeout=30s`（AGENTS 陷阱 23 同类） |
| 虚拟模型键 | 账号池冷却与流水归因用固定虚拟模型名 `image` / `systemone`（组合渠道前缀如 `glm/image`）；**不得出现在 `models.list`**——它们不是对话模型，客户端拿去聊天必 500（旧版实证） |

#### 5.8.1 `systemone.decide`（结构化决策，Jev）

params：

```json
{
  "state": "客户工单原文…",
  "questions": {
    "refund":  { "type": "noul",   "criteria": { "true": "应退款", "false": "不应退款" } },
    "team":    { "type": "choice", "criteria": { "billing": "账务问题", "tech": "技术问题", "sales": "售前咨询" } },
    "urgency": { "type": "score",  "criteria": ["极低", "低", "中", "高", "极高"] }
  },
  "model": "jev-1.13-free",
  "uid": "oczen-anonymous",
  "config": { }
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `state` | ✅ | 键必须存在（值可为空串）；上游缺失该键直接 400 |
| `questions` | ✅ | 非空 map；每项 `type` ∈ `noul/choice/score` 且**必须带 criteria**（缺省不猜） |
| `model` | — | 决策模型；缺省由插件固定（`jev-1.13-free`）。未知模型本地拒绝 `model_blocked`（上游会静默回落） |
| `uid` / `config` | — | 见 §5.8 共同约定 |

criteria 与 `answers[name]` 形状（上游语义，core/gateway **原样透传 `answers`，不改写不猜语义**）：

| type | criteria | `answers[name]` |
|---|---|---|
| `noul` | 恰好 `{"true":"…","false":"…"}` 两键 | `{"type":"noul","noul":0.92}`（0~1 概率） |
| `choice` | dict 选项→判据，≤255 项 | `{"type":"choice","choice":"billing","confidence":1,"probabilities":{…}}` |
| `score` | list，2~10 级 | `{"type":"score","score":1.83,"confidence":0.74,"legend":{…},"probabilities":{…}}` |

result：

```json
{
  "model": "jev-1.13-free",
  "answers": { "…原样透传…": null },
  "usage": { "prompt_tokens": 444, "completion_tokens": 69, "total_tokens": 513 },
  "cost": "0"
}
```

- `usage` 归一到 IPC_CHAT §5 的 token 口径（上游 `input_tokens/output_tokens` → `prompt/completion`）；未上报的字段省略，**不写 0 冒充**。
- `cost` 原样字符串（免费车道 `"0"`）；数值化记账走 core 的积分差分，不复用 `credits` 口径。
- 校验分界：core/gateway 只做「`state` 键存在 / `questions` 非空」快速失败（`bad_params`/request）；**类型、选项数、预算等渠道事实归插件**，插件不得把上游 500 原样抛回（`passthrough` 例外）。预算：`state`+`questions` 共享上游 ~32k token，超限 `prompt_too_long`；读上游响应上限 1MB（旧版 `io.LimitReader 1<<20` 同值），超限报 `truncated` 不得静默截断。
- 上游事实（oczen）：`POST {base}/systemone`，`base` 车道选择与 chat 相同（显式 `base_url` > 键控 `/zen/v1` > 匿名 `/inference/v1`），伪装头与 `Bearer public`/key 复用 chat 路径；**凭据留在插件**（LEGACY §4 待决 6）。实测单请求 0.5~1.3s，免费。

#### 5.8.2 `images.generate`（生图，0~N 参考图统一契约）

一个方法同时承载文生图与参考图生图（旧版 `/v1/images/generations` + `/v1/images/edits` 统一，W3-30）：

params：

```json
{
  "prompt": "把参考图中的柴犬戴上红色圣诞帽",
  "n": 1,
  "size": "1024x1024",
  "aspect_ratio": "1:1",
  "response_format": "b64_json",
  "output_format": "png",
  "images": [
    "https://cdn.example/a.png",
    "data:image/png;base64,iVBORw0…",
    { "b64_json": "iVBORw0…", "mime_type": "image/png", "name": "ref2" }
  ],
  "uid": "glm-xxxx",
  "config": { }
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `prompt` | ✅ | 非空 |
| `n` | — | 期望张数，缺省 1。上游单批固定多张（glm 一次 4 图）时插件按 `n` 截断；实际张数以 `data` 长度为准 |
| `size` / `aspect_ratio` | — | 二选一（OpenAI 形状 `1024x1024`/`auto` vs 比例 `1:1/3:4/4:3/9:16/16:9`）；同时给以 `aspect_ratio` 为准，都不给交给插件默认。插件**必须本地严格校验**，非法回 `bad_params`——旧版实证上游对非法比例**静默降级 1:1**（出错误图还回成功），绝不能在 core/gateway 兜 |
| `response_format` | — | `b64_json`（缺省）\| `url`。缺省选 b64：旧版实证产物 CDN 直链会过期。**直链下载与上游私有转码归插件**（如 `sfile.chatglm.cn` 追加 `?image_process=format,png` 真转 PNG） |
| `output_format` | — | `png/jpeg/webp`，可选；插件尽力，做不到不报错，在 `data[].mime_type` 回**真实** MIME |
| `images` | — | 0~N 张参考图，`[]`=文生图。元素：`"<url\|data:URI>"` 字符串简写，或 `{"url":…}` / `{"b64_json":…, "mime_type":…, "name":…}` 对象（b64 必带 `mime_type`） |
| `uid` / `config` | — | 见 §5.8 共同约定 |

**参考图处理（本契约的核心分界）**：
- 契约**不设张数上限**，怎么用多张参考图完全由插件决定：原生多图直传 / 拼版成一张并标注 `reference1..N` / 逐图多轮 / 先托管图床换公网直链。**core 与 gateway 不拼版、不下载、不托管参考图**（渠道事实归插件，W3-09）。
- **不得静默丢弃参考图**：上游有硬上限且无法合并时回 `bad_params`（scope=model）+ 可读原因（含支持张数）；做了合并/降级必须在 `note` 说明。单图硬约束的渠道（glm）多图必须拼版，不能只取第一张装作成功。
- 体积：JSONL 单帧上限 64MB、base64 膨胀 4/3 → **单次请求参考图原始字节合计 ≤ 24MB**，超限 `bad_params`；`/v1/images/*` 的 HTTP 请求体上限 32MiB（小于 chat 的 128MiB）。
- 隐私（W3-07）：需要把用户参考图上传第三方图床的插件，必须在 `config.schema` 暴露开关（默认关）并在 label 写明去向；**不得静默上传**。

result：

```json
{
  "created": 1780000000,
  "data": [
    { "url": "https://…png", "b64_json": null, "revised_prompt": "…",
      "mime_type": "image/png", "width": 1024, "height": 1024 }
  ],
  "aspect_ratio": "1:1",
  "note": "3 张参考图已拼版为 1 张（reference1..3）",
  "usage": null
}
```

- `data[].url` / `b64_json` 至少一个非空；`width/height` 是**实际**尺寸（改图时输出比例跟随输入图，不得回显请求值）；`revised_prompt` 是上游改写后的提示词（glm 在 `ct.Code`），无则省略；`usage` 未上报 = `null`，不臆造。
- 错误映射（core 执行策略，旧版 `runGLM` 口径）：`session_dead`→401；`soft_rate`→429 + **模型级**冷却；`waf_block`/`account_fault`→502 + 短冷却；`content_blocked`/`bad_params`/`passthrough`→400 不罚号；流截断且无产物→`truncated`，**不得回 `ok:true`、不得伪造产物或补 `[DONE]`**（W3-10/R36）。
- 上游事实（glm）：文生图 = 对话通道换 `assistant_id=DrawingAssistantID` + `meta_data.cogview{aspect_ratio, rm_label_watermark:true}` + SSE 收 image 项（`part.status=finish`，URL 去重保序，revised prompt 在 `ct.Code`），墙钟兜底 3min；参考图改图 = 同步 `POST /chatglm/drawing-api/v1/image/reference`（`type=Intelligent Editing`，`aspect_ratio` 占位无效，size 被上游忽略）。实测出图 12~15s/4 图、改图 17~22s、不扣积分（决议 R106）。

对外 HTTP 映射（gateway，**已落地**）：`POST /v1/systemone {state,questions,model?,channel_id?,uid?}` → core IPC `systemone.decide`；`POST /v1/images/generations` 与 `POST /v1/images/edits`（multipart 与 JSON 两种形态；`image`/`image[]` 在 gateway 归一成契约的 `images[]`）→ core IPC `images.generate`。三个端点都是**非流式** JSON 应答，不走 chat 的流式管线（W3-13 #9 只约束对话数据面，本节能力非对话）；鉴权与三协议同为 API Key。
错误体口径：`/v1/*` 一律 OpenAI 形状 `{"error":{message,type,code,scope?}}`（`type`/`code` 都填稳定 kind，`scope` 仅 ww3 内部错误带），**不得**把 core 管理面的 `{ok,error,kind,scope}` 直接透给外部客户端。

### 5.9 插件工具（`manifest.tools[]`，W3-96 取代 W3-66/W3-67）

插件可声明若干「工具」——每个工具是 manifest 里一条声明 + 插件自带的一条**普通 CLI 命令**：

```jsonc
"tools": [{ "id": "parse-doc", "description": "解析文档并输出结果。",
            "params": { "config-file": {"type":"file","required":true},
                        "limit": {"type":"integer","default":20},
                        "out": {"type":"output_file"} },
            "timeout_seconds": 60, "enable_policy": "default_off" }]
```

- **契约权威：`PLUGIN_TOOLS.md`**（字段表与硬校验、HTTP 面、文件上传/下载、few-shot、台账、样板）。
- **工具是普通 CLI（W3-96）**：`<plugin> tool [标准开关] --command <tool-id> -- <参数开关...>`，
  **args 进、stdout 出一个 JSON、退出码结束**（`PLUGIN_CLI.md §2.3`）。不是 `capabilities.control`
  方法的别名，也不走 JSONL `call` 流式协议；早期 W3-67 的 `method`/`exec.kind`/`output` 已删除。
- `params` 是 ww3 专用**紧凑参数表**（不是 JSON Schema）：`参数名 -> {type, required?, default?,
  description?, enum?}`；`type` 取 `string`/`integer`/`number`/`boolean`/`string[]`/`json`/
  `file`/`file[]`/`output_file`/`output_dir`。一个参数只有一种语义（无 `@file` 双解释）。
- **tool 不绑定插件分类**：任何插件都能声明；「只有工具、没有对话」的插件仍需实现契约必需命令
  `manifest`/`ping`/`call`（协议壳）与条件必需的 `tool`。工具不再要求也不需要声明 `capabilities.control` 方法。
- 工具默认**关闭**（`enable_policy` 缺省 `default_off`），需用户人审开启；开关键是
  `"<plugin_id>/<tool_id>"`（插件级）。
- HTTP 面 `/tools/*` 归 agent-hook；宿主把 HTTP 请求转成插件 CLI 调用；文件输入走 multipart
  上传落盘、输出由插件在 stdout JSON 的 `output_files` 显式列出。
- `systemone.decide` / `images.generate` **不走**本机制（它们有自己的 `/v1/*` 端点，见 §5.8）。

---

## 6. 拦截器（hook）特定协议

**hook 是一个插槽，不是插件的一等分类**：声明了 `capabilities.conversation` 里的
`hook.stream` / `request.prepare` 的插件即注册到 hook 插槽。同一个插件可以同时注册
model/hook/ui/tool 多个插槽。

独立 executable，按配置顺序 A→B→C：
- **请求正向传递、响应事件反向返回**；SSE 逐事件透传，**不得为逆序处理而缓存整段**。
- 三类 hook：`request.prepare`（标准化/改写请求，**已落地**，形状与回写边界见 `HOOK_PROTOCOL.md §4`）/ `response.event`（单事件流，即 `hook.stream`）/ `request.finalize`（结束状态/错误/用量摘要，**尚未定义**）。
- **下发不过滤、回写受限**：hook 拿到的请求是完整的一份（含 `channel_config`/`account_uid`/`extra`）——
  拦截器要能看见真实上下文才能作判断，**在 hook 层裁剪字段是错误设计**；回写只采纳
  `messages`/`tools`/`tool_choice`（详见 `HOOK_PROTOCOL.md §4.2`）。
- 更高权限（重试/重放上游/注入工具调用）作为**单独声明的可选能力**，不默认开放。
- 失败策略：日志/观测类 fail-open；请求变换类默认 fail-closed（可选声明可 fail-open）；流式响应崩溃中断当前流报错（不得伪造正常结束）；超时按策略跳过或终止，不得无限阻塞。
- 进程形态（W3-25/W3-49/W3-65 定案）：拦截器与渠道一样**都是一请求（一流）一进程**，不常驻；
  **只有 `call` 一种形态**，早期“拦截器按需拉起后常驻 / `stdio` 长连接”的措辞均已作废。

---

## 7. 错误

- 统一错误结构含 `kind`（全集见 IPC_CHAT §4.1）+ `scope`（request/model/account/channel）。
- 新增稳定错误码 `not_supported`（W3-30，additive）：渠道不支持某标准可选业务能力（§5.8）。scope=channel，**不冷却、不换号**（该 kind 的 `retryable` 恒为 false），core/前端转可读提示；与 `not_found`（框架对未注册方法的默认回包）对 core 等价处理。
- core 据 scope/kind 决定冷却、换号、降级、透传策略；原则：**插件报告事实，core 执行策略**——插件不得私自重试多次/换模型/吞错。
- 终止事件只能一次（completed/incomplete/error）。

---

## 8. 契约可测试性 & 注册

- 契约 = 文档 + JSON Schema + 标准样例 + 错误场景测试 + 跨语言契约测试（W3-13 边界 B）。
- JSON Schema（**契约资产，语言无关**）：
  - 对话流：`request.chat.generate.json` / `event.chat.stream.json` / `event.utils.json`；
  - 一次性能力（W3-30，invoke→result 单帧、无事件流）：`params.systemone.decide.json` / `result.systemone.decide.json` /
    `params.images.generate.json` / `result.images.generate.json`。
- 标准样例：`protocol/test/samples/*.jsonl`（对话流）与 `samples/abilities/*.jsonl`（一次性能力）。
- 跨语言断言：Node 与 Python 各一份实现，跑同一批样例（当前覆盖对话流；一次性能力的断言尚未接入，
  清单见 `protocol/test/README.md`）。
- 插件 ID/版本/协议版本由元数据提供并校验，不写死。

---

## 9. 完整样例：`auth` 控制面（loopback）交互

> 注意 `auth.status` 的入参是 `flow_id`（不是 `poll_key`），`auth.begin` 的入参是 `{method,region,values,account_uid}`
> （不是 `type`），且**登录进度不靠事件帧推送**——一次 `auth.begin` 只回一帧 result，进度全靠 core 反复调 `auth.status` 轮询（W3-19/W3-20：`begin` 与 `status` 可能在不同进程里）。

```jsonl
{"v":1,"id":"a1","op":"invoke","method":"initialize","params":{"protocol":1,"plugin_id":"traework"}}
{"v":1,"id":"a1","op":"result","ok":true,"result":{"protocol":1,"capabilities":{"control":["auth.methods","auth.begin","auth.status","auth.finish","auth.cancel","models.list"],"conversation":["chat.generate"]}}}
{"v":1,"id":"a2","op":"invoke","method":"auth.begin","params":{"method":"pkce-loopback","region":"traework"}}
{"v":1,"id":"a2","op":"result","ok":true,"result":{"flow_id":"f-7f3a","type":"loopback_callback","auth_url":"https://…/authorize?…","callback_url":"http://127.0.0.1:53291/cb","can_paste_callback":true,"next_poll_ms":1500}}
{"v":1,"id":"a3","op":"invoke","method":"auth.status","params":{"flow_id":"f-7f3a"}}
{"v":1,"id":"a3","op":"result","ok":true,"result":{"state":"waiting_callback","hint":"请完成授权；若浏览器不在本机，把回调 URL 粘贴回来"}}
{"v":1,"id":"a4","op":"invoke","method":"auth.status","params":{"flow_id":"f-7f3a"}}
{"v":1,"id":"a4","op":"result","ok":true,"result":{"state":"success","account":{"uid":"trae-9f11","nickname":"测试号","region":"traework","auth_file":"trae-9f11"}}}
{"v":1,"id":"a5","op":"invoke","method":"shutdown","params":{}}
{"v":1,"id":"a5","op":"result","ok":true,"result":{}}
```

> 凭据本身**不出现在任何帧里**—— `auth.status` 只回账号事实（`uid/nickname/region/expires_at/auth_file`），
> token 由插件自己写进 `<data>/auths/<auth_file>.json`。