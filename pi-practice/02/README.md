# 实践课 2｜组织建仓与源码分析

GitHub：`CirnoNine9`；姓名拼音：ZhongXiao；第 26 组。

## 1. 获取小组源码

小组源码来自 [WeLikeVibeCoding/pi-hunnu-2026](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)，实验检出 `main` 的 [4349e62](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52)，课程版 Pi 为 **1.5.2**。 本次在 Windows 新建隔离目录，从小组 Fork 直接 clone，核对了 origin、分支、完整提交号和 packages 目录，未另建小组 Fork。

实际 clone 地址：`https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git`

![小组仓库主页](images/github-repo.png)

![本机检出信息，来自实际 Git 输出](images/checkout.png)

## 2. 构建与模块分工

根 `package.json` 的 build 顺序：

`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`

| 模块 | 职责 | 构建命令和产物 | 直接运行依赖（仅列内部模块） |
| --- | --- | --- | --- |
| [telemetry](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/telemetry/package.json) | 提供遥测类型和数据约定。 | `tsc -p tsconfig.build.json`；主要入口 `./dist/index.js` | 无 |
| [schema](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/schema/package.json) | 用 JSON Schema 校验数据。 | `tsc -p tsconfig.build.json`；主要入口 `./dist/index.js` | 无 |
| [chord](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/chord/package.json) | 提供跨进程的对象、文档和插件运行时。 | `tsc -p tsconfig.build.json`；主要入口 `./dist/index.js` | schema、telemetry |
| [tui](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/tui/package.json) | 处理终端交互和增量渲染。 | `tsc -p tsconfig.build.json`；主要入口 `dist/index.js` | 无 |
| [codemode](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/codemode/package.json) | 提供受限的 JavaScript 执行环境。 | `tsc -p tsconfig.build.json`；主要入口 `./dist/index.js` | 无 |
| [mcp](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/mcp/package.json) | 连接 MCP 服务并提供工具。 | `tsc -p tsconfig.build.json`；主要入口 `./dist/index.js` | 无 |
| [ai](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/ai/package.json) | 适配模型目录、提供方和请求。 | `npm run generate-models && npm run build:offline`；主要入口 `./dist/index.js` | schema、telemetry |
| [durable](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/durable/package.json) | 管理持久化会话及任务。 | `tsc -p tsconfig.build.json`；主要入口 `./dist/index.js` | chord、ai、codemode、schema、telemetry |
| [env](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/env/package.json) | 为 Durable 提供远程执行环境。 | `tsc -p tsconfig.build.json`；主要入口 `./dist/index.js` | chord、durable |
| [agent](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/agent/package.json) | 管理会话消息、模型请求和工具循环。 | `tsc -p tsconfig.build.json`；主要入口 `./dist/index.js` | ai、schema |
| [coding-agent](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/4349e62a2f542e0ae7ca565f2878ba86c9ee5a52/packages/coding-agent/package.json) | CLI 入口，负责交互、会话和本地工具。 | `npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs`；主要入口 `./dist/index.js`，另生成可运行的 CLI bundle | agent、ai、codemode、mcp、tui |

构建涉及上面 11 个模块。检出目录里还有 `evals`，但不在这条根 build 命令的构建顺序中。重点核对了 `coding-agent → agent → ai` 这条路径。

## 3. 模块依赖图

箭头从使用方指向被依赖方，只画 package.json 中声明的直接运行依赖。CLI 在入口一侧，Agent / Durable / Env 负责流程和状态，AI、Schema、Telemetry 等提供公共能力。

```mermaid
flowchart TD
  telemetry["telemetry"]
  schema["schema"]
  chord["chord"]
  tui["tui"]
  codemode["codemode"]
  mcp["mcp"]
  ai["ai"]
  durable["durable"]
  env["env"]
  agent["agent"]
  coding_agent["coding-agent"]
  chord --> schema
  chord --> telemetry
  ai --> schema
  ai --> telemetry
  durable --> chord
  durable --> ai
  durable --> codemode
  durable --> schema
  durable --> telemetry
  env --> chord
  env --> durable
  agent --> ai
  agent --> schema
  coding_agent --> agent
  coding_agent --> ai
  coding_agent --> codemode
  coding_agent --> mcp
  coding_agent --> tui
```

[可编辑图源](module-deps.mmd)

## 4. 问题回答

1. 根目录的 `npm run build` 读取根 package.json，用 `&&` 串起各包的构建命令。到了子模块，npm 读取该模块自己的 scripts.build：通常运行 TypeScript 编译；AI 还需生成模型目录，CLI 还会打包。
2. 依赖通常先构建，例如 AI 依赖 Schema 和 Telemetry，其构建排在两者之后。排在一起不代表互相依赖：Telemetry 和 Schema 相邻，但两者没有直接运行依赖。
3. CLI 接收输入、管理会话界面；Agent 管理消息和工具调用循环；AI 把 Agent 的请求转给服务提供方并统一回复格式。