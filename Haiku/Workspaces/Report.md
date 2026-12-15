# 工作区对象模型

> 基于 [概览](../overview.md) 继续追踪。快照 d903fdc；静态阅读。

## 1. 问题与概念

IDE 同时打开多个项目、多个语言、多个文档，并且随编辑不断变化。Workspaces 层要回答三个问题：当前内容是什么（`Solution` 快照）、怎样变更（返回新快照）、语言服务怎样按需装配（MEF 与宿主服务）。

| 概念 | 代码实体 | 证据 |
| --- | --- | --- |
| 工作区 | `Workspace`，公开抽象分部类 | [Workspace.cs:37](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Workspace.cs#L37) |
| 解决方案快照 | `Solution`，公开分部类 | [Solution.cs:27](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/Solution.cs#L27) |
| 解决方案内部状态 | `SolutionState`，内部 sealed 分部类 | [SolutionState.cs:36](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/SolutionState.cs#L36) |
| 项目与文档状态 | `ProjectState`、`DocumentState` | [ProjectState.cs:26](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/ProjectState.cs#L26)、[DocumentState.cs:22](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/DocumentState.cs#L22) |
| MEF 宿主服务 | `MefHostServices` | [MefHostServices.cs:18](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Host/Mef/MefHostServices.cs#L18) |
| 语法生成器 | `SyntaxGenerator`（语言无关）与 `CSharpSyntaxGenerator` | [SyntaxGenerator.cs:33](../../../roslyn/src/Workspaces/Core/Portable/Editing/SyntaxGenerator.cs#L33)、[CSharpSyntaxGenerator.cs:31](../../../roslyn/src/Workspaces/CSharp/Portable/CodeGeneration/CSharpSyntaxGenerator.cs#L31) |

## 2. 不可变快照如何工作

`Solution` 的修改方法（如 `AddProject`、`RemoveProject`）返回新的 `Solution`，原对象不变（[Solution.cs:366](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/Solution.cs#L366)、[:382](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/Solution.cs#L382)）。内部由 `SolutionState`、`ProjectState`、`DocumentState` 分层承载，变化仅重建受影响的那一层。`SolutionState_Checksum.cs`、`ProjectState_Checksum.cs`、`DocumentState_LinkedFileReuse.cs` 等分部文件说明了校验和计算与链接文件复用是快照设计的一部分。

推断：`DocumentState` 中的复用逻辑让同一源文件在多个链接项目之间共享解析结果。依据是文件名 `LinkedFileReuse`，本次未核对其缓存条件。

## 3. 服务装配

- **宿主服务**：`src/Workspaces/Core/Portable/Workspace/Host/` 包含 `HostServices.cs`、`HostWorkspaceServices.cs`、`HostLanguageServices.cs`、`ILanguageService.cs`。语言服务以 `ILanguageService` 为标记接口。
- **MEF 导出**：语言相关服务在语言层以 `[ExportLanguageService(typeof(...), LanguageNames.CSharp), Shared]` 导出，例如 [CSharpOrganizeImportsService.cs:15](../../../roslyn/src/Workspaces/CSharp/Portable/OrganizeImports/CSharpOrganizeImportsService.cs#L15)。`src/Workspaces/CSharp/Portable` 中共约 13 个文件使用此模式（计数来自本次 grep）。
- **分层**：`src/Workspaces/Core/Portable` 为语言无关层，`src/Workspaces/CSharp/Portable` 与 `src/Workspaces/VisualBasic/Portable` 为语言层。

## 4. 约束与边界行为

- 文档的文本与语法树是惰性创建的：变更前后，只有被请求的层级会被重算（依据 `SolutionState` 与 `DocumentState` 的分层结构，未逐一核对缓存失效逻辑）。
- `Workspace` 的事件与注册（`Workspace_Registration.cs`、`Workspace_Events.cs`）与快照是两套机制：宿主通过事件得知变化，再取得新的快照。

## 5. 维护影响

- 新增语言服务时，应在对应语言层用 `ExportLanguageService` 导出，而不是在 Core 层硬编码语言分支。
- 对 `Solution` 公共 API 的修改需要遵守公共 API 文件的更新流程（`PublicAPI.Shipped.txt` / `PublicAPI.Unshipped.txt` 存在于 `src/Workspaces/Core/Portable`）。

## 来源

- [Solution.cs](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/Solution.cs)
- [SolutionState.cs](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/SolutionState.cs)
- [MefHostServices.cs](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Host/Mef/MefHostServices.cs)
- [CSharpOrganizeImportsService.cs](../../../roslyn/src/Workspaces/CSharp/Portable/OrganizeImports/CSharpOrganizeImportsService.cs)
