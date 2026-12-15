# 实践课5：Pi Agent 源码泛读与功能定位

- 姓名：李艺淼
- 学号：202430224081
- 小组：Team-Kawhi
## 一、实验准备

在工作目录 `D:\05_projects\OpenSource\pi-hunnu-2026` 创建 `handoff.txt`，内容为两行：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile amber-482
```

随机标识为本组的 `amber-482`。A 阶段的提问只给出文件名，没有在提问中透露启动命令。

## 二、任务 A：单轮交互与工具调用

### 1. 实际运行记录

使用本地构建的 Pi 新会话运行：

```powershell
node .\packages\coding-agent\dist\cli.js --mode json --provider deepseek --model deepseek-v4-pro '请用 `read` 工具读取当前目录的 `handoff.txt`，原样告诉我待办和启动命令。'
```

`--mode json` 事件流中实际记录到：

```text
tool_execution_start: toolName=read, args={"path":"handoff.txt","offset":1,"limit":null}
tool_execution_end:   toolName=read,
  result.content=[{"type":"text","text":"待办：补充 README 的启动说明\n启动命令：npm run demo -- --profile amber-482\n"}]
```

同一轮实验的 `[P4]` 日志（stderr）按出现顺序为：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

本次用户输入共发生 2 次模型调用、1 次 `read` 工具执行。Pi 最终回复：

```text
`handoff.txt` 内容如下：

- 待办：补充 README 的启动说明
- 启动命令：`npm run demo -- --profile amber-482`
```

### 2. 图1：单轮工具调用的代码级时序图

![图1 单轮工具调用的代码级时序图](images/图1-单轮工具调用代码级时序图.png)

### 3. 调用路径核对

- **输入入口**：`packages/coding-agent/src/modes/interactive/interactive-mode.ts` 的 `setupEditorSubmitHandler()` 中 `this.defaultEditor.onSubmit`（第 3325 行）。普通消息先进入 `pendingUserInputs` 或 `onInputCallback`（第 3516–3519 行）；主循环 `run()` 通过 `const userInput = await this.getUserInput()`（第 1294 行）取出后调用 `await this.session.prompt(userInput)`（第 1296 行）。
- **会话到 Agent**：`AgentSession.prompt()`（`agent-session.ts` 第 2175 行）→ `_preparePrompt()` → `_startRun()`（第 1956 行）→ `this.agent.prompt(messages)`（第 1982 行）。
- **启动循环**：`Agent.prompt()`（`agent.ts` 第 382 行）→ `normalizePromptInput()` 生成 user 消息 → `runPromptMessages()` → `runAgentLoop()`（`agent-loop.ts` 第 111 行）→ `runLoop()`。
- **模型与文件边界**：`streamAssistantResponse()`（`agent-loop.ts` 第 391 行）中调用 `streamFunction(config.model, llmContext, { ... })`（第 414 行）。`coding-agent` 的 `sdk.ts` 通过 `streamFn` 调用 `modelRuntime.streamSimple(model, context, requestOptions)`（第 422 行）；`deepseek` 走 `openai-completions` 适配器，最终由 `client.chat.completions.create(params, requestOptions).withResponse()`（`openai-completions.ts` 第 384–385 行）向远端 DeepSeek 模型服务发出 HTTP 请求并接收流式响应。
- **工具执行与 `read` 的文件读取方式**：模型返回的 `toolCall` 为 `read({ path: 'handoff.txt', offset: 1, limit: null })`。`agent-loop.ts` 中 `toolCalls = message.content.filter(c => c.type === 'toolCall')`（第 268 行）→ `executeToolCalls()`（第 279 行）→ `prepared.tool.execute(...)`（第 837 行）。`read.ts` 中 `createReadToolDefinition().execute()`（第 245 行）执行 `resolveReadPathAsync()`（第 267 行）、`ops.access()`（第 270 行），`detectImageMimeType()` 返回 `undefined` 后进入文本分支。因为 `offset = 1`、`limit = null` 满足 `isStreamableRange(offset, limit)`，且默认 `ops.createReadStream` 存在，所以实际走 `selectLinesFromStream(ops.createReadStream(absolutePath, { signal }), startLine, limit, signal)`（第 302–307 行）。`readLocalFileChunks()`（第 81–91 行）使用 `fsOpen` 和 `handle.createReadStream(...)` 分块读取，`selectLinesFromStream()` 用 `for await (const chunk of chunks)`（第 213 行）逐块解码并保留所选行。**因此本次实际是流式分块读取，不是 `selectLinesFromBuffer(await ops.readFile(...))`（第 308 行）的整文件缓冲分支。**
- **显示回复**：`agent-loop.ts` 在收到流事件时发出 `message_update`（第 447–451 行），结束时发出 `message_end`（第 466 行）。`AgentSession._handleAgentEvent()`（第 1166 行）调用 `_emit()`（第 1211 行）；交互层在 `subscribeToAgent()`（第 3525 行）中订阅并进入 `handleEvent()`（第 3531 行）。`case "message_update"`（第 3649 行）执行 `this.streamingComponent.updateContent(this.streamingMessage, true)` 并 `this.ui.requestRender()`（第 3652、3681 行）；`case "message_end"`（第 3685 行）执行 `updateContent(..., false)` 并 `ui.requestRender()`（第 3698、3724 行），用户在这一步看到最终回复。

## 三、任务 B：恢复上次会话与新建会话

### 1. 恢复旧会话（-c）

退出 Pi 后，在同一个项目目录用 `-c` 恢复 A 阶段会话。为了自动采集文本输出，实际运行命令为：

```powershell
node .\packages\coding-agent\dist\cli.js -c --print --provider deepseek --model deepseek-v4-pro '接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。'
```

`-c` 恢复的是 A 阶段的会话文件：

```text
C:\Users\李艺淼lym\.pi\agent\sessions\--D--05_projects-OpenSource-pi-hunnu-2026--\2026-12-15T01-27-25-148Z_01a2774f-c0db-701a-973b-b6b056cc53ed.jsonl
```

该文件的条目在恢复后追加，大小从 28724 字节变为 30741 字节。恢复后设置 `--print` 的 stderr 只有一条：

```text
[P4] Agent 即将请求模型
```

没有出现 `[P4] 工具结果已加入上下文`，因此这次回答没有调用工具。实际回复：

````text
README 启动说明草稿：

## 启动

```bash
npm run demo -- --profile amber-482
```

说明：本次会话只拿到交接单中的完整启动命令 `npm run demo -- --profile amber-482`，没有关于该命令作用、前置依赖或输出内容的额外信息。若要补充命令用途说明，需要先读取 README 现有结构和 `package.json` 中的 `demo` 脚本定义。
````

### 2. 新建会话

新会话使用同一目录、同一模型的独立 Pi 进程，运行命令不加 `-c`（等价于交互界面的 `/new`；`/new` 的源码路径见图2右支）：

```powershell
node .\packages\coding-agent\dist\cli.js --print --provider deepseek --model deepseek-v4-pro '接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。'
```

生成的新会话文件为：

```text
C:\Users\李艺淼lym\.pi\agent\sessions\--D--05_projects-OpenSource-pi-hunnu-2026--\2026-12-15T01-27-53-488Z_01a27750-2f8f-70eb-aba7-981028773835.jsonl
```

stderr 同样只有一条 `[P4] Agent 即将请求模型`，没有工具结果日志，说明没有调用工具。实际回复：

```text
我无法完成这个任务。

本次会话中没有任何交接单内容，也没有上次待办的具体信息——我没有跨会话记忆，当前上下文里不存在这些材料。我也没有项目的 README 或启动命令的记录，因此无法起草启动说明。

请把交接单原文（或其中关于启动命令的部分）粘贴给我，我再据此为 README 起草。
```

### 3. 图2：恢复旧会话和新建会话的对照图

![图2 恢复会话与新建会话对照图](images/图2-恢复会话与新建会话对照图.png)

### 4. 对比结果

| 项目 | 恢复旧会话（-c） | 新建会话（等价于 /new） |
|---|---|---|
| 会话历史 | 加载 A 阶段保存的会话文件，包含 handoff.txt 的 user 提问、assistant toolCall、toolResult 和 assistant 回答 | 空会话，没有 A 阶段聊天历史 |
| 发送给模型的聊天消息 | A 阶段历史消息 + 本次 user 提问 | 仅本次 user 提问 |
| 是否调用工具 | 否 | 否 |
| 模型调用次数 | 1 | 1 |
| 是否写出完整启动命令 | 是，写出 `npm run demo -- --profile amber-482` | 否，说明缺少交接单内容和命令 |
| 会话文件 | 仍是 A 的同一会话文件，追加了新消息 | 生成新的会话文件 |

### 5. 源码依据

- **恢复旧会话**：`main.ts` 中 `if (parsed.continue) return SessionManager.continueRecent(cwd, sessionDir)`（第 479–481 行）。`continueRecent()` 调用 `findMostRecentSession()` 找到最近会话文件并构造 `SessionManager`；`_setSessionFile()` 调用 `loadEntriesFromFile()`（`session-manager.ts` 第 1040 行）加载历史条目。随后 `createAgentSession()`（`sdk.ts` 第 191 行）执行 `const existingSession = sessionManager.buildSessionContext()`（第 210 行），并把 `existingSession.messages` 放入 `new Agent({ initialState: { messages: existingSession.messages, ... } })`（第 403–410 行）。所以恢复后 Agent 的消息列表里包含 A 阶段全部聊天消息。
- **新建会话**：交互层 `onSubmit` 中 `if (text === "/new")`（`interactive-mode.ts` 第 3429–3431 行）调用 `handleClearCommand()`（第 7117 行），再调用 `this.runtimeHost.newSession()`（第 7120 行）。`AgentSessionRuntime.newSession()`（`agent-session-runtime.ts` 第 226 行）通过 `SessionManager.create(this.cwd, sessionDir)`（第 238–242 行）创建空会话并重建运行时。新会话随后进入 `createAgentSession()` 时，`sessionManager.buildSessionContext()` 的 `messages` 为空，因此 `Agent` 的聊天历史为空。
- **两条分支共同点**：用户后续提问都经过 `AgentSession.prompt() → _startRun() → this.agent.prompt(messages) → runAgentLoop() → streamAssistantResponse() → streamFunction(config.model, llmContext, { ... })`。系统提示和工具定义在两种情况下都存在，差别在于 `llmContext.messages` 中是否包含恢复出的 A 阶段聊天消息；恢复分支的请求额外携带了 A 阶段 `read` 返回的 `handoff.txt` 工具结果，因此模型能写出完整启动命令。