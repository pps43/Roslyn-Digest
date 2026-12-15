# 分析器驱动与源生成器

> 基于 [概览](../overview.md) 继续追踪。快照 d903fdc；静态阅读，未运行分析器。

## 1. 问题与概念

编译器不仅产出程序，还要运行第三方与内置的**诊断分析器**（`DiagnosticAnalyzer`），并允许分析器或**源生成器**在编译期间添加新源文件。Roslyn 用一个统一的驱动（`AnalyzerDriver`）把这些回调按事件分组调度。

| 概念 | 代码实体 | 证据 |
| --- | --- | --- |
| 分析器基类 | `DiagnosticAnalyzer`，公开抽象类 | [DiagnosticAnalyzer.cs:13](../../../roslyn/src/Compilers/Core/Portable/DiagnosticAnalyzer/DiagnosticAnalyzer.cs#L13) |
| 驱动基类 | `AnalyzerDriver`，内部抽象分部类 | [AnalyzerDriver.cs:28](../../../roslyn/src/Compilers/Core/Portable/DiagnosticAnalyzer/AnalyzerDriver.cs#L28) |
| 语言相关驱动 | `AnalyzerDriver<TLanguageKindEnum>` | [AnalyzerDriver.cs:2430](../../../roslyn/src/Compilers/Core/Portable/DiagnosticAnalyzer/AnalyzerDriver.cs#L2430) |
| 工作区源生成 | `Workspace` 的 SourceGeneration 分部 | [Workspace_SourceGeneration.cs:16](../../../roslyn/src/Workspaces/Core/Portable/Workspace/Workspace_SourceGeneration.cs#L16) |

## 2. 代码实体

`src/Compilers/Core/Portable/DiagnosticAnalyzer/` 中的主要文件：

- `AnalyzerDriver.cs` 及其分部文件：`AnalyzerDriver.CompilationData.cs`（编译级数据）、`AnalyzerDriver.DeclarationAnalysisData.cs`（声明级数据）、`AnalyzerDriver.ExecutableCodeBlockAnalyzerActions.cs`（可执行代码块级回调）、`AnalyzerDriver.GroupedAnalyzerActions.cs`（按分析器分组的回调）、`AnalyzerDriver.EventProcessedState.cs`（事件处理状态）。
- `AnalyzerExecutor.cs`：执行单个回调、捕获异常并报告诊断（`AnalyzerExecutor.AnalyzerDiagnosticReporter.cs` 负责报告）。
- `AnalyzerManager.cs`：分析器的注册与执行上下文（`AnalyzerManager.AnalyzerExecutionContext.cs`）。
- `AnalyzerFileReference.cs`、`AnalyzerAssemblyLoader.cs`：分析器程序集的加载。
- `AnalyzerConfigOptions.cs`、`AnalyzerConfigOptionsProvider.cs`：`.editorconfig` 等配置的选项提供。

源生成器相关目录：`src/Compilers/Core/Portable/SourceGeneration/` 与 `src/Workspaces/Core/Portable/SourceGeneration/`。

仓库内的分析器与代码风格：

- `src/Analyzers/{Core,CSharp,VisualBasic}`：IDE 代码风格分析器与修复（具体规则编号未逐一核对）。
- `src/CodeStyle/{Core,CSharp,VisualBasic,Tools}`：可随编译器一起分发的代码风格分析器；`src/CodeStyle/Tools/Program.cs` 是其工具入口。

## 3. 运行机制

1. 驱动根据分析器注册的动作（如编译、符号、语法节点、代码块动作）形成分组。`AnalyzerDriver<TLanguageKindEnum>` 以语言的语法类型枚举作为分组键（[AnalyzerDriver.cs:2430](../../../roslyn/src/Compilers/Core/Portable/DiagnosticAnalyzer/AnalyzerDriver.cs#L2430)）。
2. 编译过程中的事件被推送给驱动，驱动以 `EventProcessedState` 记录已处理的进度，避免重复执行。
3. 每个回调由 `AnalyzerExecutor` 执行；异常被包装为诊断，而不是导致编译失败（推断：依据 `AnalyzerExecutor` 的报告类与命名，未逐行核对异常路径）。

修复与重构属于 Workspaces 的扩展点：`CodeFixProvider`（[CodeFixProvider.cs:17](../../../roslyn/src/Workspaces/Core/Portable/CodeFixes/CodeFixProvider.cs#L17)）与 `CodeRefactoringProvider`（[CodeRefactoringProvider.cs:17](../../../roslyn/src/Workspaces/Core/Portable/CodeRefactorings/CodeRefactoringProvider.cs#L17)）由 IDE 在用户触发时调用，与诊断驱动是两条独立路径。

## 4. 约束与边界行为

- 分析器按语言分组，因此 C# 与 VB 的分析器不能直接共享 `TLanguageKindEnum`。
- 分析器加载失败会以 `AnalyzerLoadFailureEventArgs` 等形式上报（`AnalyzerLoadFailureEventArgs.cs` 存在于 DiagnosticAnalyzer 目录），不应被当作编译错误静默忽略。

## 5. 维护影响

- 修改分析器动作的分组方式会影响所有内置与第三方分析器的执行时机，应配合分析器测试。
- 新增代码风格规则通常需要在 `src/CodeStyle` 或 `src/Analyzers` 中同时提供分析器与修复器，并在对应目录中添加测试（见 [Tooling-Build-Test](../Tooling-Build-Test/Report.md)）。

## 来源

- [AnalyzerDriver.cs](../../../roslyn/src/Compilers/Core/Portable/DiagnosticAnalyzer/AnalyzerDriver.cs)
- [DiagnosticAnalyzer.cs](../../../roslyn/src/Compilers/Core/Portable/DiagnosticAnalyzer/DiagnosticAnalyzer.cs)
- [CodeFixProvider.cs](../../../roslyn/src/Workspaces/Core/Portable/CodeFixes/CodeFixProvider.cs)
- [CodeRefactoringProvider.cs](../../../roslyn/src/Workspaces/Core/Portable/CodeRefactorings/CodeRefactoringProvider.cs)
