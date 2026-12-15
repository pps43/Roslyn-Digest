# 术语表

| 术语或别名 | 本项目中的含义与适用范围 | 代码定位与证据 | 详细页面 |
| --- | --- | --- | --- |
| 绿节点（Green node） | 内部不可变语法节点，不保存父节点与位置，可跨编辑复用 | [GreenNode.cs:21](../../roslyn/src/Compilers/Core/Portable/Syntax/GreenNode.cs#L21) | [语法与解析](Syntax/Report.md) |
| 红节点（Red node） | 公开的 `SyntaxNode`，包装绿节点并提供父指针与位置 | [SyntaxNode.cs:27](../../roslyn/src/Compilers/Core/Portable/Syntax/SyntaxNode.cs#L27) | [语法与解析](Syntax/Report.md) |
| 绑定（Binding） | 把语法节点解析为符号与绑定树的过程 | [CSharpCompilation.cs:2721](../../roslyn/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs#L2721) | [绑定](Binding/Report.md) |
| 绑定器（Binder） | 负责某一作用域内名字查找与语义解析的对象；由 `BinderFactory` 按节点与位置提供 | [BinderFactory.cs:16](../../roslyn/src/Compilers/CSharp/Portable/Binder/BinderFactory.cs#L16) | [绑定](Binding/Report.md) |
| 符号（Symbol） | 声明实体的表示，如类型、方法、字段 | `src/Compilers/CSharp/Portable/Symbols/` | [绑定](Binding/Report.md) |
| 绑定树（Bound tree） | 已解析、带类型信息的执行结构，由 `BoundNodes.xml` 描述 | [BoundNodes.xml](../../roslyn/src/Compilers/CSharp/Portable/BoundTree/BoundNodes.xml) | [绑定](Binding/Report.md)、[降级](Lowering-Emit/Report.md) |
| 语义模型（SemanticModel） | 对外提供符号与类型查询的入口 | [SemanticModel.cs:37](../../roslyn/src/Compilers/Core/Portable/Compilation/SemanticModel.cs#L37) | [绑定](Binding/Report.md) |
| 降级（Lowering） | 把语法糖转换为更低层等价结构的过程，由 `LocalRewriter` 等完成 | [MethodCompiler.cs:1512](../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L1512) | [降级与发射](Lowering-Emit/Report.md) |
| 流分析（Flow analysis） | 对方法体进行可达性、赋值等分析并重写的阶段 | [MethodCompiler.cs:1151](../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L1151) | [降级与发射](Lowering-Emit/Report.md) |
| 代码生成器（CodeGenerator） | 把方法体转换为 IL 的组件 | [CodeGenerator.cs](../../roslyn/src/Compilers/CSharp/Portable/CodeGen/CodeGenerator.cs) | [降级与发射](Lowering-Emit/Report.md) |
| 发射（Emit） | 写出程序集、PDB、XML 文档的公开过程 | [Compilation.cs:2711](../../roslyn/src/Compilers/Core/Portable/Compilation/Compilation.cs#L2711) | [降级与发射](Lowering-Emit/Report.md) |
| 编辑继续（Edit and Continue） | 运行中修改代码后增量发射的能力，依赖 `SemanticEdit` | `src/Compilers/CSharp/Portable/Emitter/EditAndContinue/` | [降级与发射](Lowering-Emit/Report.md) |
| 分析器驱动（AnalyzerDriver） | 按事件分组调度诊断分析器回调的组件 | [AnalyzerDriver.cs:28](../../roslyn/src/Compilers/Core/Portable/DiagnosticAnalyzer/AnalyzerDriver.cs#L28) | [分析器驱动](Analyzers/Report.md) |
| 源生成器（Source generator） | 在编译期间向编译添加源文件的扩展 | `src/Compilers/Core/Portable/SourceGeneration/` | [分析器驱动](Analyzers/Report.md) |
| 代码修复（CodeFix） | 针对诊断给出修复方案的扩展点 | [CodeFixProvider.cs:17](../../roslyn/src/Workspaces/Core/Portable/CodeFixes/CodeFixProvider.cs#L17) | [分析器驱动](Analyzers/Report.md)、[IDE 功能](Features/Report.md) |
| 代码重构（CodeRefactoring） | 用户触发的代码变换扩展点 | [CodeRefactoringProvider.cs:17](../../roslyn/src/Workspaces/Core/Portable/CodeRefactorings/CodeRefactoringProvider.cs#L17) | [IDE 功能](Features/Report.md) |
| 解决方案（Solution） | 不可变快照，包含所有项目与文档 | [Solution.cs:27](../../roslyn/src/Workspaces/Core/Portable/Workspace/Solution/Solution.cs#L27) | [工作区对象模型](Workspaces/Report.md) |
| 工作区（Workspace） | 持有当前 `Solution` 并发出变更事件的宿主抽象 | [Workspace.cs:37](../../roslyn/src/Workspaces/Core/Portable/Workspace/Workspace.cs#L37) | [工作区对象模型](Workspaces/Report.md) |
| 宿主服务（Host services） | 由宿主提供、按语言装配的服务集合 | `src/Workspaces/Core/Portable/Workspace/Host/` | [工作区对象模型](Workspaces/Report.md) |
| ExportLanguageService | MEF 特性，用于按语言导出服务 | [CSharpOrganizeImportsService.cs:15](../../roslyn/src/Workspaces/CSharp/Portable/OrganizeImports/CSharpOrganizeImportsService.cs#L15) | [工作区对象模型](Workspaces/Report.md) |
| 校验和（Checksum） | 用于识别解决方案内容是否相同、驱动远程同步的标识 | `src/Workspaces/Core/Portable/Workspace/Solution/SolutionState_Checksum.cs` | [远程进程](Remote/Report.md) |
| 资产（Asset） | 远程同步的解决方案内容单元 | `src/Workspaces/Remote/ServiceHub/Host/AssetProvider.cs` | [远程进程](Remote/Report.md) |
| ServiceHub | Visual Studio 的进程间服务框架，Roslyn 远程进程基于它 | `src/Workspaces/Remote/ServiceHub/` | [远程进程](Remote/Report.md) |
| LSP | 语言服务器协议，VS Code 等客户端通过它与 Roslyn 通信 | `src/LanguageServer/` | [语言服务器](LanguageServer/Report.md) |
| VBCSCompiler | 常驻的编译器服务进程，供命令行编译复用 | [BuildServerController.cs:23](../../roslyn/src/Compilers/Server/VBCSCompiler/BuildServerController.cs#L23) | [编译器进程](CompilerHost/Report.md) |
| ExternalAccess | 面向外部组件的稳定 API 命名空间（按名称推断用途） | `src/Features/Core/Portable/ExternalAccess/` | [IDE 功能](Features/Report.md) |
| Syntax.xml / BoundNodes.xml | 语法与绑定树的描述文件，驱动代码生成 | [Syntax.xml](../../roslyn/src/Compilers/CSharp/Portable/Syntax/Syntax.xml)、[BoundNodes.xml](../../roslyn/src/Compilers/CSharp/Portable/BoundTree/BoundNodes.xml) | [生成工具](Tooling-Build-Test/Report.md) |
| PublicAPI.Shipped / Unshipped | 记录公共 API 的文本文件，发布前后分别维护 | `src/Compilers/CSharp/Portable/PublicAPI.Unshipped.txt` | [生成工具](Tooling-Build-Test/Report.md) |

## 同名异义

- **Diagnostic**：编译器诊断与分析器诊断共用词汇，但分别由 `Compilation` 与 `AnalyzerDriver` 管理。
- **Syntax**：既指语法节点类型（`*Syntax`），也指语法树整体（`SyntaxTree`）。阅读时以上下文区分。
