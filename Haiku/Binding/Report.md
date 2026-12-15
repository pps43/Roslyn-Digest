# 绑定、符号与语义模型

> 基于 [概览](../overview.md) 与 [语法与解析](../Syntax/Report.md) 继续追踪。快照 d903fdc；静态阅读。

## 1. 问题与概念

语法树只描述"写了什么"，编译器还需要知道"名字指向哪个声明""表达式的类型是什么""哪个重载被选中"。这一步称为**绑定（binding）**：把语法节点映射到 `Symbol`（声明实体）与 `BoundNode`（已解析的执行树）。对外的查询入口是 `SemanticModel`。

| 概念 | 代码实体 | 证据 |
| --- | --- | --- |
| C# 编译对象 | `CSharpCompilation`，sealed partial 类 | [CSharpCompilation.cs:44](../../../roslyn/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs#L44) |
| 按语法节点获取绑定器 | `CSharpCompilation.GetBinder(CSharpSyntaxNode)` | [CSharpCompilation.cs:2721-2723](../../../roslyn/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs#L2721-L2723) |
| 绑定器工厂 | `BinderFactory` | [BinderFactory.cs:16](../../../roslyn/src/Compilers/CSharp/Portable/Binder/BinderFactory.cs#L16) |
| 按节点和位置取绑定器 | `BinderFactory.GetBinder(node, position, ...)` | [BinderFactory.cs:109](../../../roslyn/src/Compilers/CSharp/Portable/Binder/BinderFactory.cs#L109)、[:124](../../../roslyn/src/Compilers/CSharp/Portable/Binder/BinderFactory.cs#L124) |
| 语义查询抽象 | `SemanticModel`，Core 层抽象类 | [SemanticModel.cs:37](../../../roslyn/src/Compilers/Core/Portable/Compilation/SemanticModel.cs#L37) |

## 2. 代码实体

- **绑定器**：`src/Compilers/CSharp/Portable/Binder/` 约 118 个文件。按语言构造分工，例如 `Binder_Expressions.cs`、`Binder_Invocation.cs`（方法调用与重载解析相关）、`Binder_Patterns.cs`、`Binder_Lambda.cs`。`Binder.cs` 是基类。
- **模式匹配**：`DecisionDagBuilder.cs` 与 `DecisionDagBuilder_ListPatterns.cs` 把模式转换为决策 DAG（具体算法未逐行核对）。
- **符号**：`src/Compilers/CSharp/Portable/Symbols/` 约 131 个文件，是声明实体的表示。
- **绑定树**：`src/Compilers/CSharp/Portable/BoundTree/BoundNodes.xml` 描述已绑定节点形状，由生成器产出 `Generated/BoundNodes.xml.Generated.cs`。
- **辅助目录**：`Declarations/`（声明表）、`FlowAnalysis/`（流分析）、`Operations/`（`IOperation` 树）。

## 3. 运行机制

1. 语义查询先定位语法节点所在的语法树，由 `CSharpCompilation.GetBinder` 委托给该树的 `BinderFactory`（[CSharpCompilation.cs:2723](../../../roslyn/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs#L2723)）。
2. `BinderFactory` 根据节点类型与位置返回适当的绑定器链（[BinderFactory.cs:109-124](../../../roslyn/src/Compilers/CSharp/Portable/Binder/BinderFactory.cs#L109-L124)）。绑定器链与作用域一一对应，因此同一语法节点在不同位置可能需要不同绑定器。
3. 绑定结果以符号与绑定树的形式保存；诊断通过 `BindingDiagnosticBag` 收集（`BindingDiagnosticBag.cs` 存在于 Binder 目录）。

推断：绑定是按需进行的，只有被查询或被编译的方法体才会绑定。依据是 `GetBinder` 以节点为入口的调用方式；本次未核对懒加载的具体缓存策略。

## 4. 约束与边界行为

- `CompilationStage`（Core 层 `Compilation/CompilationStage.cs`）区分声明阶段与方法体阶段的诊断。后续发射流程会据此决定是否继续（见 [Lowering-Emit](../Lowering-Emit/Report.md)）。
- 语义模型的查询是只读的，不修改编译对象；需要"假设性"绑定时使用 speculative 机制，本次未展开其实现。

## 5. 维护影响

- 新增语法或语义特性通常需要同时改动：语法（[Syntax](../Syntax/Report.md)）、绑定器、符号、绑定树节点、降级。修改其中一层时，应确认 `BoundNodes.xml` 与生成代码保持同步。
- 修改 `BinderFactory` 的节点→绑定器映射会影响 IDE 的语义查询结果，应配合语义测试（测试组织见 [Tooling-Build-Test](../Tooling-Build-Test/Report.md)）。

## 来源

- [CSharpCompilation.cs](../../../roslyn/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs)
- [BinderFactory.cs](../../../roslyn/src/Compilers/CSharp/Portable/Binder/BinderFactory.cs)
- [SemanticModel.cs](../../../roslyn/src/Compilers/Core/Portable/Compilation/SemanticModel.cs)
- [BoundNodes.xml](../../../roslyn/src/Compilers/CSharp/Portable/BoundTree/BoundNodes.xml)
