# 降级、代码生成与发射

> 基于 [绑定](../Binding/Report.md) 继续追踪。快照 d903fdc；静态阅读，未编译、未运行发射。

## 1. 问题与概念

绑定之后的语义树仍含有语言级结构（`foreach`、`async`、迭代器、闭包、`switch` 模式等）。发射器只能输出 IL，所以需要把这些结构**降级（lowering）**为更低层的等价形式，再交给代码生成器和元数据写入器。

## 2. 入口与阶段

| 阶段 | 代码实体 | 证据 |
| --- | --- | --- |
| 公共发射 API（Core 层） | `Compilation.Emit(...)` 多个重载 | [Compilation.cs:2711](../../../roslyn/src/Compilers/Core/Portable/Compilation/Compilation.cs#L2711)；本次未逐行核对其到 `CompileMethods` 的完整调用链 |
| Core 层的抽象方法 | `internal abstract bool CompileMethods(...)` | [Compilation.cs:2521](../../../roslyn/src/Compilers/Core/Portable/Compilation/Compilation.cs#L2521) |
| C# 实现 | `CSharpCompilation.CompileMethods` | [CSharpCompilation.cs:3663](../../../roslyn/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs#L3663) |
| 方法体编译器 | `MethodCompiler` | [MethodCompiler.cs](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs) |
| 代码生成器 | `CodeGen.CodeGenerator` | [CodeGenerator.cs](../../../roslyn/src/Compilers/CSharp/Portable/CodeGen/CodeGenerator.cs) |

### 2.1 `CompileMethods` 的门控

`CSharpCompilation.CompileMethods` 先收集声明阶段（`CompilationStage.Declare`）的诊断。仅输出元数据（metadata-only）的模式下，若存在声明错误则直接返回 `false`，不进入方法体生成；同时该模式会排除 `ERR_ConcreteMissingBody` 诊断（[CSharpCompilation.cs:3663-3690](../../../roslyn/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs#L3663-L3690)）。

## 3. 方法体流水线

`MethodCompiler.cs` 中按行号可见的主要步骤如下。注意：同一方法在不同分支（如 [:310](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L310)、[:802](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L802)、[:1376](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L1376)）都会进入 `GenerateMethodBody`，因此下列顺序是代表性路径，未覆盖所有分支。

```mermaid
flowchart TD
    A["绑定后的方法体"] --> B["RefSafetyAnalysis.Analyze<br/>ref 安全分析"]
    B --> C["FlowAnalysisPass.Rewrite<br/>流分析重写"]
    C --> D["LocalRewriter.Rewrite<br/>语法糖降级"]
    D --> E["GenerateMethodBody"]
    E --> F["new CodeGen.CodeGenerator"]
    F --> G["Optimizer.Optimize<br/>栈优化"]
    G --> H["IL 字节码"]
```

图下证据：`RefSafetyAnalysis.Analyze` [MethodCompiler.cs:1055](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L1055)；`FlowAnalysisPass.Rewrite` [:1151](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L1151)；`LocalRewriter.Rewrite` [:1512](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L1512)；`GenerateMethodBody` 定义 [:1636](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L1636)，内部创建代码生成器 [:1670](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs#L1670)；`Optimizer.Optimize` [CodeGenerator.cs:141](../../../roslyn/src/Compilers/CSharp/Portable/CodeGen/CodeGenerator.cs#L141)。

## 4. 降级的组织方式

`src/Compilers/CSharp/Portable/Lowering/` 按语言结构分目录：

- `LocalRewriter/`：大量 `LocalRewriter_*.cs` 分部类，每个文件处理一种语法糖，例如 `LocalRewriter_Call.cs`（[:16](../../../roslyn/src/Compilers/CSharp/Portable/Lowering/LocalRewriter/LocalRewriter_Call.cs#L16)）、`LocalRewriter_Await.cs`、`LocalRewriter_BinaryOperator.cs`。
- `ClosureConversion/`：闭包捕获转换。
- `AsyncRewriter/`、`IteratorRewriter/`、`StateMachineRewriter/`：`async` 与迭代器的状态机生成。
- `Instrumentation/`：插桩（与覆盖率或诊断相关，未逐一核对）。
- `SpillSequenceSpiller.cs`：处理表达式中间值溢出到临时变量的情况（以文件名与定位推断，未逐行核对）。

## 5. 发射与元数据写入

- `src/Compilers/CSharp/Portable/Emitter/`：`Model/`（发射期的模块与符号模型）、`EditAndContinue/`（热重载与编辑继续）、`NoPia/`（嵌入互操作类型）。
- `src/Compilers/Core/Portable/Emit/`：`EmitOptions.cs`、`SemanticEdit.cs`（编辑继续的语义编辑）、`EditAndContinueMethodDebugInformation.cs`。
- 元数据与调试信息由 `PEWriter/`、`NativePdbWriter/`、`DiaSymReader/` 等目录负责（Core 层）。

## 6. 约束与边界行为

- 仅元数据模式（metadata-only）下，方法体不生成，且声明错误会阻止发射（见 2.1）。
- 编辑继续需要 `SemanticEdit` 描述的变化，与普通发射共享大量代码路径，但本次未追踪其差异分支。
- 降级分散在多个分部类中，阅读时应以 `LocalRewriter` 的分部文件为单位，而不是按文件名猜测顺序。

## 7. 维护影响

- 新增语法糖通常在 `LocalRewriter_*.cs` 中新增一个分部文件，并在 `LocalRewriter` 的分派处接入。
- 修改方法体流水线的顺序（如把 `FlowAnalysisPass` 移到 `LocalRewriter` 之后）会影响诊断与 IL 结构，应依赖相应的 Emit 与 Semantic 测试（见 [Tooling-Build-Test](../Tooling-Build-Test/Report.md)）。

## 来源

- [MethodCompiler.cs](../../../roslyn/src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs)
- [CodeGenerator.cs](../../../roslyn/src/Compilers/CSharp/Portable/CodeGen/CodeGenerator.cs)
- [CSharpCompilation.cs](../../../roslyn/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs)
- [Compilation.cs（Core）](../../../roslyn/src/Compilers/Core/Portable/Compilation/Compilation.cs)
