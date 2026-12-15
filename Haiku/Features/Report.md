# IDE 功能

> 基于 [工作区对象模型](../Workspaces/Report.md) 与 [分析器驱动](../Analyzers/Report.md) 继续追踪。快照 d903fdc；静态阅读。

## 1. 问题与概念

IDE 功能（补全、重命名、查找引用、快速修复、重构等）大多是语言无关的算法，只在语法和符号层面有语言差异。Roslyn 把它们放在 `Features` 层：Core 层放通用逻辑，`CSharp`/`VisualBasic` 层放语言实现，通过 Workspaces 的扩展点接入。

## 2. 组织方式

`src/Features/Core/Portable/` 按功能分目录，其中与本文档相关的包括：

- 扩展点相关：`CodeFixes/`、`CodeRefactorings/`、`CodeFixesAndRefactorings/`、`Diagnostics/`。
- 编辑器行为：`Completion/`、`Formatting/`、`Highlighting/`、`FindUsages/`、`BraceMatching/`。
- 重构与生成：`ExtractMethod/`、`IntroduceVariable/`、`InlineMethod/`、`ChangeSignature/`、`GenerateConstructors/` 等。
- 对外稳定接口：`ExternalAccess/`，用于向外部组件提供受控 API。
- 其他：`EditAndContinue/`、`CodeLens/`、`InlineHints/`、`Copilot/`（目录存在，未展开）。

语言实现位于 `src/Features/CSharp/Portable/` 与 `src/Features/VisualBasic/Portable/`。例如 [ConvertToTopLevelStatementsCodeFixProvider.cs](../../../roslyn/src/Features/CSharp/Portable/ConvertProgram/ConvertToTopLevelStatementsCodeFixProvider.cs) 位于 `ConvertProgram/` 目录，属于按功能分组的修复实现。

## 3. 功能如何接入

1. 语言实现继承 Workspaces 的扩展基类（如 `CodeFixProvider`，[CodeFixProvider.cs:17](../../../roslyn/src/Workspaces/Core/Portable/CodeFixes/CodeFixProvider.cs#L17)），并通过 `[ExportCodeFixProvider]` 等属性导出。
2. 宿主（LSP 或 Visual Studio）在用户触发时，从 MEF 中枚举这些提供器，传入 `Document` 与诊断，获取 `CodeAction`。
3. `CodeAction` 产出的是新的 `Solution` 变更，由宿主应用（见 [Workspaces](../Workspaces/Report.md) 的不可变快照模型）。

## 4. 约束与边界行为

- 语言无关的 Features 代码不能直接引用 C# 语法类型；需要语言差异时通过 `ILanguageService`（见 Workspaces）获取语言服务。
- 长耗时功能应接受 `CancellationToken`，这是仓库的通用约定（见 [概览](../overview.md)）。
- 远程执行的功能需要对应的远程服务（见 [Remote](../Remote/Report.md)）。

## 5. 维护影响

- 新增快速修复应在 `src/Features/CSharp/Portable/<功能>/` 下添加实现，并附带测试。测试目录为 `src/Features/CSharpTest` 等。
- 修改 `ExternalAccess` 中的公开契约会影响外部消费者，需要同步审查。

## 来源

- [CodeFixProvider.cs](../../../roslyn/src/Workspaces/Core/Portable/CodeFixes/CodeFixProvider.cs)
- [ConvertToTopLevelStatementsCodeFixProvider.cs](../../../roslyn/src/Features/CSharp/Portable/ConvertProgram/ConvertToTopLevelStatementsCodeFixProvider.cs)
