# 实践课4：Pi Agent 的模型调用与运行流程

- 姓名：李艺淼
- 学号：202430224081
- 小组：Team-Kawhi
- 小组角色：组员
- 实验环境：Windows、PowerShell、VS Code
- 小组代码仓库：https://github.com/Team-Kawhi/pi-hunnu-2026

## 一、源码修改（任务一）

修改文件：`packages/agent/src/agent-loop.ts`。

1. 在模型调用前打印日志。`streamAssistantResponse` 中 `const response = await streamFunction(...)` 上方新增：

```ts
console.error("[P4] Agent 即将请求模型");
const response = await streamFunction(config.model, llmContext, {
```

2. 在工具结果加入上下文后打印日志。`runLoop` 的 `for (const result of toolResults)` 循环内新增：

```ts
for (const result of toolResults) {
	currentContext.messages.push(result);
	console.error("[P4] 工具结果已加入上下文");
	newMessages.push(result);
}
```

修改后的行号：工具结果日志在第 285 行，模型请求日志在第 413 行。

实际源码差异：

```diff
diff --git a/packages/agent/src/agent-loop.ts b/packages/agent/src/agent-loop.ts
index 24497b29b..0169c82a1 100644
--- a/packages/agent/src/agent-loop.ts
+++ b/packages/agent/src/agent-loop.ts
@@ -282,6 +282,7 @@ async function runLoop(
 
 				for (const result of toolResults) {
 					currentContext.messages.push(result);
+					console.error("[P4] 工具结果已加入上下文");
 					newMessages.push(result);
 				}
 			}
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
 	const resolvedApiKey =
 		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;
 
+	console.error("[P4] Agent 即将请求模型");
 	const response = await streamFunction(config.model, llmContext, {
 		...config,
 		apiKey: resolvedApiKey,
```

![S1 模型调用前的日志](images/S1-模型调用日志.png)

![S2 工具结果写入后的日志](images/S2-工具结果日志.png)

## 二、重新编译与启动（任务二）

在仓库根目录执行：

```powershell
npm run build
$LASTEXITCODE
node .\packages\coding-agent\dist\cli.js
```

构建退出码为 `0`，最终生成 `packages\coding-agent\dist\bundle`，共 84 个文件、9.4 MiB。

![S3a 构建输出上半](images/S3a-构建输出上半.png)

![S3b 构建输出下半](images/S3b-构建输出下半.png)

启动命令执行成功后打开 Pi v1.5.2 交互界面，当前目录为 `pi-hunnu-2026`：

![S4 Pi 交互界面](images/S4-Pi交互界面.png)

## 三、两次会话对比（任务三）

在仓库根目录创建 `practice4.txt`，内容为：

```text
P4-KAWHI-LYM-2026
```

两次会话均使用 `deepseek-v4-pro`，并且都作为独立的新会话运行。为了方便完整分离模型回复（stdout）和 `[P4]` 日志（stderr），两次会话采用 `--print --no-session` 运行，不续接历史会话。

### 会话 A：直接问答

```powershell
node .\packages\coding-agent\dist\cli.js --print --no-session --provider deepseek --model deepseek-v4-pro "请直接用一句话解释什么是 Git 分支。"
```

实际输出顺序：

```text
[P4] Agent 即将请求模型
Git 分支是一个指向某次提交的可移动指针，让你能在独立的开发线路上并行修改代码而不影响主线路。
```

![S5 会话A直接问答](images/S5-会话A直接问答.png)

### 会话 B：读取文件

```powershell
node .\packages\coding-agent\dist\cli.js --print --no-session --provider deepseek --model deepseek-v4-pro "请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。"
```

实际输出顺序：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
文件中的实验代号是：`P4-KAWHI-LYM-2026`
```

![S6 会话B读取文件](images/S6-会话B读取文件.png)

使用 `--mode json` 记录的同一次会话 B 事件流证明 `read` 工具的实际执行：

```json
{"type":"tool_execution_start","toolCallId":"call_00_VaWCc68XbIb6FxWO9tfy4010","toolName":"read","args":{"path":"practice4.txt","offset":null,"limit":null}}
{"type":"tool_execution_end","toolCallId":"call_00_VaWCc68XbIb6FxWO9tfy4010","toolName":"read","result":{"content":[{"type":"text","text":"P4-KAWHI-LYM-2026\n"}],"structuredContent":"P4-KAWHI-LYM-2026\n"},"isError":false,"durationMs":3}
```

![S6b read 工具执行记录](images/S6b-read工具执行记录.png)

### 对比结果

| 项目 | 会话 A：直接问答 | 会话 B：读取文件 |
|---|---|---|
| 输入指令 | 请直接用一句话解释什么是 Git 分支。 | 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。 |
| 是否调用工具 | 否 | 是，调用 `read` 读取 `practice4.txt` |
| `[P4]` 日志（按出现顺序） | `[P4] Agent 即将请求模型` | `[P4] Agent 即将请求模型` → `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型` |
| 模型调用轮数 | 1 | 2 |
| 工具结果数量 | 0 | 1 |
| 最终回复 | Git 分支是一个指向某次提交的可移动指针，让你能在独立的开发线路上并行修改代码而不影响主线路。 | 文件中的实验代号是：`P4-KAWHI-LYM-2026` |

## 四、运行流程分析

会话 A 的指令只要求直接解释概念，模型不需要读取本地文件，因此没有工具调用。Agent 只调用一次模型，日志中出现 1 条 `[P4] Agent 即将请求模型`，没有出现 `[P4] 工具结果已加入上下文`。

会话 B 的完整过程如下：

1. Agent 把用户指令放入上下文，第一次请求模型，出现 `[P4] Agent 即将请求模型`。
2. 模型返回一个 `read` 工具调用，参数为 `{"path":"practice4.txt"}`。模型本身不访问本地文件。
3. 本地 Pi 的 `read` 工具执行读取，得到 `P4-KAWHI-LYM-2026\n`。
4. Agent 把工具结果写入 `currentContext.messages`，此时出现 `[P4] 工具结果已加入上下文`。
5. Agent 再次请求模型，出现第二条 `[P4] Agent 即将请求模型`。这次请求的上下文里多了 `read` 返回的文件内容，模型据此给出最终回复。

结论：

- 实际读取文件的是本地 Pi 的 `read` 工具，由 `agent` 运行时调度执行，不是远程模型服务。
- 下一轮模型请求比第一轮多带了 `read` 工具返回的文件内容，即 `practice4.txt` 中的实验代号 `P4-KAWHI-LYM-2026`。
- 两条日志分别对应循环的两个位置：`agent-loop.ts` 第 413 行的日志在每次 `streamFunction` 模型请求前打印；第 285 行的日志在每条工具结果 `push` 到 `currentContext` 后打印。因此一次工具调用成功后会看到“请求模型 → 工具结果入上下文 → 再次请求模型”的顺序。

## 五、运行流程简图

![运行流程简图](images/运行流程简图.png)

流程为：`coding-agent` 负责 CLI/TUI 交互并提供 `read` 等工具实现；`agent` 的 `agent-loop` 维护上下文、执行工具并驱动循环；`ai` 的 `streamFunction` 把上下文组织成模型请求并解析流式响应；最右侧是远程模型服务 `DeepSeek V4 Pro`。

说明：S1、S2 为 VS Code 编辑窗口截图，S4 为 Pi 交互界面截图；S3、S5、S6、S6b 为实际运行输出整理的终端记录图。

