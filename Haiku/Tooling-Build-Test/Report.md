# 生成工具、工程脚本与测试组织

> 基于 [概览](../overview.md) 继续追踪。快照 d903fdc；本次未执行任何构建或测试。

## 1. 问题与概念

Roslyn 有大量"按规则产出的代码"：语法节点、绑定树节点、IOperation 接口、错误事实表、ANTLR 语法文件。这些内容由 `Syntax.xml`、`BoundNodes.xml` 等描述文件驱动生成，因此维护者需要知道"改哪里、生成什么"。同时仓库的构建、CI 与测试入口分布在根目录脚本、`eng/` 与 Azure Pipelines 文件中。

## 2. 生成器

| 生成器 | 目录 | 输入 → 输出 |
| --- | --- | --- |
| C# 语法 | `src/Tools/CompilerGeneratorTools/Source/CSharpSyntaxGenerator` | `Syntax.xml` → `Syntax/*.cs` 与语法文法（生成代码位于 `Grammar/GrammarGenerator.cs`） |
| 绑定树 | `src/Tools/CompilerGeneratorTools/Source/BoundTreeGenerator` | `BoundNodes.xml` → `Generated/BoundNodes.xml.Generated.cs` |
| IOperation | `src/Tools/CompilerGeneratorTools/Source/IOperationGenerator` | 操作树定义 → `IOperation` 相关生成代码 |
| 错误事实 | `src/Tools/CompilerGeneratorTools/Source/CSharpErrorFactsGenerator` | → `Generated/ErrorFacts.Generated.cs` |
| VB 语法与错误事实 | `VisualBasicSyntaxGenerator`、`VisualBasicErrorFactsGenerator` | 同上，面向 VB |

C# 生成物位于 `src/Compilers/CSharp/Portable/Generated/`，包括 `BoundNodes.xml.Generated.cs`、`ErrorFacts.Generated.cs` 与 `CSharp.Generated.g4`。统一入口是 `eng/generate-compiler-code.cs`（以及 `eng/generate-compiler-code.cmd`）。

**约定**：生成文件不手改。`src/Compilers/CSharp/Portable/Syntax/Syntax.xml`、`src/Compilers/CSharp/Portable/BoundTree/BoundNodes.xml` 才是真正的源。

## 3. 构建、测试与 CI 入口

- 根目录：`Build.cmd`/`build.sh`、`Restore.cmd`/`restore.sh`、`Test.cmd`/`test.sh`，分别对应 Windows 与 Unix 的入口。
- `global.json`：指定 .NET SDK `11.0.100`（`rollForward: patch`），工具链 dotnet `11.0.100`，运行时 `10.0.10`（[global.json:2-13](../../../roslyn/global.json#L2-L13)）。
- `eng/`：`build.sh`、`build.ps1`、`cibuild.sh`、`prepare-tests.sh`、`pipelines/`、`config/`、`common/`、`isolated/`。`eng/common` 在仓库记忆文件中被描述为由同步工具管理，本次未核对其同步机制。
- 流水线：根目录 `azure-pipelines*.yml`（PR 验证、官方构建、集成测试等，数量较多，本次只确认存在）。

## 4. 测试组织

测试按**语言 × 功能**分目录：

- 公共测试基础设施：`src/Compilers/Test/Core/`，包括 `CompilationVerifier.cs`（编译并校验 IL 或运行结果）、`CommonTestBase.cs`、`AssemblyLoadTestFixture.cs`。
- C# 编译器测试：`src/Compilers/CSharp/Test/` 下按主题分目录，如 `Semantic/`（语义）、`Symbol/`（符号）、`Emit/`、`Emit2/`、`Emit3/`（发射与 CodeGen）、`CSharp15/`、`CSharp16/`（语言版本）、`IOperation/`、`EndToEnd/`、`CommandLine/`。
- 工作区与 IDE 测试：`src/Workspaces/*Test*`、`src/Features/*Test*`、`src/EditorFeatures/Test`、`src/LanguageServer/*UnitTests*`。
- 仓库 `src/Test` 下包含性能与栈深度相关的专用工程（如 `Perf/StackDepthTest`）。

仓库内 `.github/memory/testing/` 有按区域的测试约定文档。这些文件面向代理，本文档只把它们当作线索，不作为行为证据。

## 5. 约束与边界行为

- `global.json` 锁定 SDK，而 `rollForward: patch` 允许补丁版本前滚；本地使用不同 SDK 时可能遇到版本不匹配错误（推断，依据配置文件内容）。
- 生成器的输出被提交到仓库，因此修改生成器后需要重新生成并提交生成物，否则 CI 可能出现差异。

## 6. 维护影响

- 改语法：改 `Syntax.xml` → 运行生成脚本 → 修改绑定、降级与测试。
- 改绑定树：改 `BoundNodes.xml` → 运行生成脚本 → 修改 `LocalRewriter`、`Binder` 等相关分部类。
- 改公共 API：更新 `PublicAPI.Unshipped.txt`，发布时移入 `PublicAPI.Shipped.txt`（文件位于各编译器与工作区目录）。

## 来源

- [global.json](../../../roslyn/global.json)
- [eng/generate-compiler-code.cs](../../../roslyn/eng/generate-compiler-code.cs)
- [GrammarGenerator.cs](../../../roslyn/src/Tools/CompilerGeneratorTools/Source/CSharpSyntaxGenerator/Grammar/GrammarGenerator.cs)
- [CommonTestBase.cs](../../../roslyn/src/Compilers/Test/Core/CommonTestBase.cs)
