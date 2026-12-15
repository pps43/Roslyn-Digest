# Roslyn 概览

> 快照：`dotnet/roslyn` d903fdc（分析日期 2026-12-15）。入口：[index](index.md)。

## 1. 它是什么

Roslyn 是 .NET 编译器平台：C# 与 VB 编译器本体，加上基于同一套公开 API 构建的语言服务、IDE 功能和 LSP 服务器。仓库规模（`repo_profile` 扫描，包含测试、Razor 子树与生成代码，因此不等于"编译器行数"）：约 22,051 个源码文件、约 757 万非空行，C# 占绝大多数，其次为 VB.NET。

贯穿全仓库的设计选择有三条，之后各模块都会反复出现：

1. **不可变快照。** 语法树、`Compilation`、`SemanticModel`、`Solution`、`Project`、`Document` 都是只读对象；修改通过返回新实例完成。`Solution` 的 `AddProject`、`RemoveProject` 即返回新的 `Solution`([src/Workspaces/Core/Portable/Workspace/Solution/Solution.cs:366](../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/Solution.cs#L366)、[:382](../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/Solution.cs#L382))。
2. **红绿语法树。** 公开的 `SyntaxNode` 包装内部不可变的 `GreenNode`，后者不保存父节点与位置，使子树可以跨版本复用（见 [Syntax 报告](Syntax/Report.md)）。
3. **MEF 组合服务。** 语言相关服务通过 `[ExportLanguageService]` 导出、由 MEF 装配（见 [Workspaces](Workspaces/Report.md)、[LanguageServer](LanguageServer/Report.md)）。

## 2. 主数据流

编译器路径（命令行与 IDE 共用同一核心）：

```mermaid
flowchart LR
    T["SourceText"] --> P["Lexer / LanguageParser<br/>(红绿 SyntaxTree)"]
    P --> C["CSharpCompilation<br/>(BinderFactory 按需绑定)"]
    C --> S["SemanticModel<br/>符号与绑定查询"]
    C --> M["MethodCompiler<br/>流分析 → Lowering → CodeGen"]
    M --> E["Compilation.Emit<br/>PE / PDB / XML 文档"]
```

IDE 路径：`Workspace` 持有当前 `Solution` 快照 → 功能取得 `Document` 的语义模型 → 计算出新的 `Document` 或 `Solution` → 宿主应用变更。大型工作区的分析可通过 ServiceHub 在独立进程中进行（见 [Remote](Remote/Report.md)）。

## 3. 模块地图

| 模块 | 对应源码 | 报告 |
| --- | --- | --- |
| 语法与解析 | `src/Compilers/Core/Portable/Syntax`、`src/Compilers/CSharp/Portable/Parser`、`Syntax` | [Syntax](Syntax/Report.md) |
| 绑定、符号与语义模型 | `src/Compilers/CSharp/Portable/Binder`、`Symbols`、`BoundTree` | [Binding](Binding/Report.md) |
| 降级、代码生成与发射 | `src/Compilers/CSharp/Portable/Compiler`、`Lowering`、`CodeGen`、`Emitter`、`src/Compilers/Core/Portable/Emit` | [Lowering-Emit](Lowering-Emit/Report.md) |
| 分析器驱动与源生成器 | `src/Compilers/Core/Portable/DiagnosticAnalyzer`、`SourceGeneration`、`src/Analyzers`、`src/CodeStyle` | [Analyzers](Analyzers/Report.md) |
| 编译器进程与命令行 | `src/Compilers/CSharp/csc`、`src/Compilers/Server/VBCSCompiler` | [CompilerHost](CompilerHost/Report.md) |
| 工作区对象模型 | `src/Workspaces/Core/Portable/Workspace`、`MEF`、`Editing` | [Workspaces](Workspaces/Report.md) |
| 远程进程（ServiceHub） | `src/Workspaces/Remote`、`src/Workspaces/Core/Portable/Remote` | [Remote](Remote/Report.md) |
| IDE 功能 | `src/Features/Core/Portable`、`src/Features/CSharp/Portable` | [Features](Features/Report.md) |
| 语言服务器（LSP） | `src/LanguageServer` | [LanguageServer](LanguageServer/Report.md) |
| 生成工具与工程脚本 | `src/Tools/CompilerGeneratorTools`、`eng/`、根目录脚本 | [Tooling-Build-Test](Tooling-Build-Test/Report.md) |

## 4. 分层依赖

仓库的 OSS 项目分层图见 [docs/Layering.md](../../roslyn/docs/Layering.md)（箭头指向依赖方）：Compilers 位于最底层，Workspaces、CodeStyle、Scripting 在其上，Features 再上一层，LanguageServer 与 VBCSCompiler 位于顶层。这一分层解释了为何编译器不依赖 IDE，而 IDE 功能可以直接使用编译器 API。注意：该图是仓库文档的表述，本文档未逐一核对全部项目引用关系。

## 5. 不在本次覆盖范围内的部分

- `src/Razor`（合并自 dotnet/razor 的独立子树）、`src/VisualStudio`、`src/ExpressionEvaluator`、`src/Interactive`、`src/Scripting`：仅记录存在，未深入分析。
- VB 编译器只在结构层面提及（生成的 `Syntax.xml.*.Generated.vb` 等），未展开其绑定与降级细节。
- 测试代码只做组织结构说明，未逐个审阅测试用例。
