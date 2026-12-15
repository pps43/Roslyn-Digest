# 语法与解析

> 基于 [概览](../overview.md) 继续追踪。快照 d903fdc；静态阅读，未运行解析器。

## 1. 问题与概念

编译器和 IDE 对同一份源码的需求不同：编译器要高效地产出语法结构，IDE 要在编辑时增量复用、并且能从任意节点向上找父节点、取位置。Roslyn 的答案是把语法树拆成两层：内部的 **绿节点**（green，纯数据、不可变、可跨版本共享）和公开的 **红节点**（red，按需包装绿节点，带父指针与绝对位置）。

| 概念 | 代码实体 | 证据 |
| --- | --- | --- |
| 绿节点 | `GreenNode`，内部抽象类 | [GreenNode.cs:21](../../../roslyn/src/Compilers/Core/Portable/Syntax/GreenNode.cs#L21) |
| 红节点 | `SyntaxNode`，公开抽象类，字段 `_parent` 与 `Position` | [SyntaxNode.cs:27](../../../roslyn/src/Compilers/Core/Portable/Syntax/SyntaxNode.cs#L27)、[:29](../../../roslyn/src/Compilers/Core/Portable/Syntax/SyntaxNode.cs#L29) |
| 语法树 | `SyntaxTree`，公开抽象类 | [SyntaxTree.cs:22](../../../roslyn/src/Compilers/Core/Portable/Syntax/SyntaxTree.cs#L22) |
| C# 词法器 | `Lexer`，继承 `AbstractLexer` | [Lexer.cs:71](../../../roslyn/src/Compilers/CSharp/Portable/Parser/Lexer.cs#L71)、[AbstractLexer.cs:12](../../../roslyn/src/Compilers/CSharp/Portable/Parser/AbstractLexer.cs#L12) |
| C# 解析器 | `LanguageParser`，继承 `SyntaxParser` | [LanguageParser.cs:20](../../../roslyn/src/Compilers/CSharp/Portable/Parser/LanguageParser.cs#L20)、[SyntaxParser.cs:19](../../../roslyn/src/Compilers/CSharp/Portable/Parser/SyntaxParser.cs#L19) |
| 解析回退点 | `SyntaxParser` 的 ResetPoint 部分类 | [SyntaxParser.ResetPoint.cs:9](../../../roslyn/src/Compilers/CSharp/Portable/Parser/SyntaxParser.ResetPoint.cs#L9) |

## 2. 代码实体与生成关系

具体的 C# 语法类型（如 `ClassDeclarationSyntax.cs`）位于 `src/Compilers/CSharp/Portable/Syntax/`。它们的形状由 `Syntax.xml` 描述，相应的 VB 版本位于 `src/Compilers/VisualBasic/Portable/Syntax/Syntax.xml`。生成器在 `src/Tools/CompilerGeneratorTools/Source/CSharpSyntaxGenerator`，生成入口为 `eng/generate-compiler-code.cs`。

`src/Compilers/CSharp/Portable/Generated/` 中还包含 `CSharp.Generated.g4`（ANTLR 语法文件）与 `BoundNodes.xml.Generated.cs` 等生成物。

注意：本次没有逐个核对 `Syntax/` 目录中哪些文件是生成物、哪些是手写 partial 类，相关结论以生成器与 `Syntax.xml` 为准。

## 3. 运行机制

1. 词法器把文本切成标记，解析器（`LanguageParser`）基于 `SyntaxParser` 的通用能力构造绿节点。
2. 构造出的绿树被 `SyntaxTree` 持有，树的根以红节点的形式对外暴露。
3. 红节点在构造时接收 `(GreenNode green, SyntaxNode parent, int position)`（[SyntaxNode.cs:32](../../../roslyn/src/Compilers/Core/Portable/Syntax/SyntaxNode.cs#L32) 起），因此同一绿子树可在不同父节点、不同位置下复用。

推断：红节点的子节点是访问时才创建的。依据是构造函数仅保存父节点与位置，未在本次阅读中核对 `GetNodeSlot` 的实现。

## 4. 约束与边界行为

- 列表节点不能作为父节点：`SyntaxNode` 构造函数在 Debug 下断言 `parent?.Green.IsList != true`（[SyntaxNode.cs:32-40](../../../roslyn/src/Compilers/Core/Portable/Syntax/SyntaxNode.cs#L32-L40)）。这意味着列表是绿树中的中间结构，对外暴露时必须通过其所属的非列表节点。
- 红节点携带的 `Position` 是绝对位置，因此绿树本身不能保存位置信息，否则无法跨编辑复用。

## 5. 维护影响

- 修改语法形状时应改 `Syntax.xml` 后重新生成，而不是手改生成文件；入口命令可参考 `eng/generate-compiler-code.cs`（仓库内的 `.cmd` 与 `.sh` 配套脚本未逐一核对）。
- 修改解析逻辑时，回退点（`ResetPoint`）的状态恢复需要同步检查，本次未追踪其所有调用方。

## 来源

- [GreenNode.cs](../../../roslyn/src/Compilers/Core/Portable/Syntax/GreenNode.cs)
- [SyntaxNode.cs](../../../roslyn/src/Compilers/Core/Portable/Syntax/SyntaxNode.cs)
- [SyntaxTree.cs](../../../roslyn/src/Compilers/Core/Portable/Syntax/SyntaxTree.cs)
- [LanguageParser.cs](../../../roslyn/src/Compilers/CSharp/Portable/Parser/LanguageParser.cs)、[Lexer.cs](../../../roslyn/src/Compilers/CSharp/Portable/Parser/Lexer.cs)
- [Syntax.xml（C#）](../../../roslyn/src/Compilers/CSharp/Portable/Syntax/Syntax.xml)
