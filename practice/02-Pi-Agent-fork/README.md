# 实践课2：组织建仓与源码分析

- 姓名：李艺淼
- 学号：202430224081
- 小组：Team-Kawhi
- 小组角色：组员
- 实验环境：Windows、PowerShell、VS Code
- 重点分析模块：`coding-agent`、`agent`、`ai`、`schema`

## 一、源码获取与版本确认

- 小组仓库：https://github.com/Team-Kawhi/pi-hunnu-2026
- 实际 Clone 地址：https://github.com/Team-Kawhi/pi-hunnu-2026.git
- 本地目录：`D:\05_projects\OpenSource\pi-hunnu-2026`

![小组组织仓库](images/小组组织仓库.png)

在 PowerShell 中执行：

```powershell
git clone --branch main https://github.com/Team-Kawhi/pi-hunnu-2026.git
cd pi-hunnu-2026
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

源码下载成功，当前分支为 `main`，origin 为上述小组仓库地址，工作区未列出修改文件。

完整 Commit：`c3cc91632d0a1950fb122605b190233f2aa0006e`

![S1 本地仓库来源与版本](images/S1-本地仓库来源与版本.png)

在 VS Code 中展开 `packages`，查看源码目录。

![本地源码目录](images/本地源码目录.png)

## 二、构建顺序

项目采用 Monorepo 和 npm Workspaces 管理多个模块。根目录 `package.json` 的 `scripts.build` 规定默认构建顺序：

```text
telemetry → schema → chord → tui → codemode → mcp → ai
→ durable → env → agent → coding-agent
```

实际目录包含 12 个模块，其中 `evals` 不在默认构建链中，由独立的 `eval` 脚本调用。

## 三、模块功能与依赖分析

依据各模块的 `package.json`、`README.md`、构建配置及源码入口整理。表中路径相对于 `packages/对应模块/`；TSC 表示 `tsc -p tsconfig.build.json`，`dist/` 包含 JS 与类型声明入口。

| 模块 | 主要功能 | build 命令及预期产物 | 直接内部依赖 | 功能依据（文件及符号） |
|---|---|---|---|---|
| `telemetry` | 遥测接口、追踪、指标及内存记录。 | TSC → `dist/` | 无 | src/index.ts：TelemetryContext、createTypedSpanStarter、InMemoryTelemetryContext |
| `schema` | 构造 JSON Schema 并将规则编译为闭包，校验数据而不使用 eval，支持 Draft 7 和 2020-12。 | TSC → `dist/` | 无 | `src/index.ts`： builders.ts 的 obj、str，以及 validator.ts 的 compile、Validator |
| `chord` | 跨进程对象、状态管理及插件热重载。 | TSC → `dist/` | schema、telemetry | `src/index.ts`： contracts、host、documents、link、store；README 的 createHost 示例 |
| `tui` | 终端组件、差分渲染及输入输出。 | TSC → `dist/`；另有三平台 `build:native:*`，不属于默认 build | 无 | `src/index.ts`： TuiMainScreen、TuiAltScreen、ProcessTerminal |
| `codemode` | 在 QuickJS/Wasm 沙箱中执行模型生成的 JavaScript，通过注入工具访问外部能力。 | TSC → `dist/` | 无 | `src/index.ts`： runtime/host.ts 的 CodemodeSandbox、runtime/inline.ts 的 InlineCodemodeSandbox |
| `mcp` | 独立 MCP 客户端，提供 JSON-RPC 协议及 stdio、管道、Streamable HTTP 传输。 | TSC → `dist/` | 无 | `src/index.ts`： client.ts 的 McpClient、transports/stdio.ts 的 StdioTransport |
| `ai` | 统一模型调用与流式输出，管理模型、认证、工具参数及使用量。 | 生成模型数据后执行 build:offline：检查数据、TSC、复制 provider 数据；产物 `dist/`（含 providers/data） | schema、telemetry | `src/index.ts`： models.ts、auth/credential-store.ts、utils/event-stream.ts、utils/validation.ts |
| `durable` | 持久化会话、任务和文档；将工作提交到存储以支持中断恢复。 | TSC → `dist/` | chord、ai、codemode、schema、telemetry | `src/index.ts`： Harness、GenerationTask、createSession、MemoryStorage，并从 chord/watch 导入导出类型 |
| `env` | 远程执行环境：通过 SSH 部署 Rust 守护进程，提供远程文件、进程和终端操作。 | TSC → `dist/`；另有独立 `build:daemon` 调用 Cargo，不属于默认 build | chord、durable | `src/index.ts`： RemoteExecutionEnv、connectSsh、deployDaemon、RemoteProcess |
| `agent` | 智能体循环、状态管理、工具调用及事件流。 | TSC → `dist/` | ai、schema | `src/index.ts`： agent.ts、agent-loop.ts；README 的 Agent.prompt、subscribe 示例 |
| `coding-agent` | 编程智能体 CLI，整合会话、模型、读写编辑及 Shell 工具、扩展和交互模式。 | build:unbundled 执行 TSC、设置入口可执行属性并复制资源，再由 build-coding-agent-bundle.mjs 打包；产物 `dist/`、`dist/bundle/cli.js`、`dist/bundle/rpc-entry.js` | agent、ai、codemode、mcp、tui | `src/index.ts`： AgentSession、createAgentSession、createReadTool、createEditTool、InteractiveMode |
| `evals` | 编程智能体行为评估，包含宿主评估、文档效果评估及审计。 | 没有 build；eval 执行宿主及文档评估；tsconfig 设置 noEmit，无标准编译产物 | 无；开发：ai、coding-agent | README 的 File conventions；package.json 的 eval:host、eval:docs、eval:audit；tsconfig.json 的 noEmit |

“无”表示未声明相应内部依赖。产物依据构建脚本及配置推定，未实际执行构建。

## 四、模块依赖关系图

![模块依赖关系图](images/模块层级与依赖关系图.png)

可编辑图源：[Mermaid](模块依赖关系图.mmd)。

实线表示普通依赖（18 条），虚线表示开发依赖（2 条），箭头从使用方指向被依赖方。未声明内部可选依赖或对等依赖。

按模块职责划分：`schema`、`telemetry` 为基础层；`ai`、`chord`、`tui`、`codemode`、`mcp` 为服务层；`agent`、`durable` 为运行层；`coding-agent`、`env` 为应用与执行环境层；`evals` 为评估层。此划分为本实验的分析结果。

## 五、实验问题

### 1. 根目录与子模块的 npm run build 有什么区别？

根目录通过 `cd` 和 `&&` 按顺序调度 11 个子模块的构建，任一步失败则停止。子模块负责实际编译或打包，例如 `agent` 执行 TSC，`ai` 还生成模型数据，`coding-agent` 还复制资源并打包 CLI。依据为根目录及各模块的 `package.json` 中的 `scripts.build`。

### 2. 构建顺序与模块依赖有什么关系？相邻模块一定存在依赖吗？

通常先构建被依赖模块。例如 `packages/agent/tsconfig.build.json` 将 pi-ai 映射至 `../ai/dist/index.d.ts`，因此先构建 `ai`。默认顺序满足全部 18 条普通内部依赖的先后约束。

相邻构建模块不一定有直接依赖，例如 `telemetry` 与 `schema`、`tui` 与 `codemode`。构建顺序是线性安排，不能代替依赖图。

### 3. 选择一条至少涉及三个模块的依赖路径并说明分工

`coding-agent → agent → ai → schema`

- `coding-agent`：通过 `AgentSession` 提供编程会话和工具。
- `agent`：通过 `Agent.prompt` 发起任务，组织工具执行和事件流。
- `ai`：通过 `models.stream` 等接口统一模型调用。
- `schema`：通过 `obj`、`str` 构造规则，通过 `compile`、`Validator` 提供校验能力。

三条依赖边分别依据 `packages/coding-agent/package.json`、`packages/agent/package.json`、`packages/ai/package.json` 的 `dependencies` 字段，功能依据为相应 README 和源码入口。该路径为包级依赖，而非完整函数调用链。

## 六、实验总结

本次实践完成了小组源码获取、版本检查、构建顺序及模块依赖分析，了解了 Pi 对用户交互、智能体运行、模型调用和数据校验的职责划分。
