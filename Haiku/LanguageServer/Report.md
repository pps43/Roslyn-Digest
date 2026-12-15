# 语言服务器（LSP）

> 基于 [IDE 功能](../Features/Report.md) 与 [工作区对象模型](../Workspaces/Report.md) 继续追踪。快照 d903fdc；静态阅读。

## 1. 问题与概念

VS Code 的 C# 扩展等非 Visual Studio 客户端通过 **LSP（语言服务器协议）** 与 Roslyn 通信。该服务器把 LSP 请求翻译为 Workspaces 与 Features 的调用，并把结果翻译回 LSP 响应。

## 2. 入口与启动

`src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/Program.cs`：

- [:29](../../../roslyn/src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/Program.cs#L29)：`LanguageServerCommandLine.CreateCommand(RunAsync)` 创建命令行。
- [:39](../../../roslyn/src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/Program.cs#L39)：`RunAsync` 为主入口，先校验启动模式。
- [:43-53](../../../roslyn/src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/Program.cs#L43-L53)：参数约束，例如 `--daemon` 必须配合 `--pipe`、不能与 `--clientProcessId` 同用；`--stdio` 与 `--pipe` 互斥；二者必须指定其一。
- [:63](../../../roslyn/src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/Program.cs#L63)：`LanguageServerConnectionManager`，管理与客户端的连接。
- [:126](../../../roslyn/src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/Program.cs#L126)：`LanguageServerExportProviderBuilder.CreateExportProviderAsync` 构建 MEF 导出提供器，因此 LSP 服务与 Workspaces 使用同一套组合机制。
- [:138](../../../roslyn/src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/Program.cs#L138)：遥测会话。

守护进程模式（daemon）与 `DaemonConnection/` 目录相关，用于复用一个常驻服务器；具体复用策略未逐行核对。

## 3. 服务器与服务容器

- [RoslynLanguageServer.cs:23](../../../roslyn/src/LanguageServer/Protocol/RoslynLanguageServer.cs#L23)：`RoslynLanguageServer` 继承 `SystemTextJsonLanguageServer<RequestContext>`，实现 `IOnInitialized`。底层通用框架在 `src/LanguageServer/Microsoft.CommonLanguageServerProtocol.Framework`。
- [LspServices.cs:20](../../../roslyn/src/LanguageServer/Protocol/LspServices/LspServices.cs#L20)：`LspServices` 持有 `FrozenDictionary<string, Lazy<ILspService, LspServiceMetadataView>>`，即按元数据惰性加载的 LSP 服务，服务由 MEF 发现。

## 4. 请求处理

LSP 处理器位于 `src/LanguageServer/Protocol/Handler/<功能>/`，例如：

- `Handler/Completion/CompletionHandler.cs`（补全）。
- `Handler/Definitions/GoToDefinitionHandler.cs`（[:18](../../../roslyn/src/LanguageServer/Protocol/Handler/Definitions/GoToDefinitionHandler.cs#L18)）继承 `AbstractGoToDefinitionHandler`（[AbstractGoToDefinitionHandler.cs:20](../../../roslyn/src/LanguageServer/Protocol/Handler/Definitions/AbstractGoToDefinitionHandler.cs#L20)），后者实现 `ILspServiceDocumentRequestHandler`。

请求经 `RoslynRequestExecutionQueue.cs` 排队执行。队列是否按文档或按类型分区未逐行核对。

## 5. 约束与边界行为

- 处理器通过 `Document` 操作，因此 LSP 请求的语义与 IDE 功能共享同一快照；请求之间的一致性依赖于快照的不可变性（见 [Workspaces](../Workspaces/Report.md)）。
- 启动参数组合有硬性检查（见 2 节），不符合时直接以 `Contract` 断言失败，而不是静默降级。

## 6. 维护影响

- 新增 LSP 功能通常包括：在 `Handler/<功能>` 中新增处理器，在 `LspServices` 能发现的位置导出，并在 `Protocol` 的能力声明中注册。
- 修改启动参数要同步检查 `ServerExitCodes.cs` 与 `ServerConfiguration`。

## 来源

- [Program.cs（LanguageServer）](../../../roslyn/src/LanguageServer/Microsoft.CodeAnalysis.LanguageServer/Program.cs)
- [RoslynLanguageServer.cs](../../../roslyn/src/LanguageServer/Protocol/RoslynLanguageServer.cs)
- [LspServices.cs](../../../roslyn/src/LanguageServer/Protocol/LspServices/LspServices.cs)
- [GoToDefinitionHandler.cs](../../../roslyn/src/LanguageServer/Protocol/Handler/Definitions/GoToDefinitionHandler.cs)
