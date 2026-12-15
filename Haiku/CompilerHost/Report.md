# 编译器进程与命令行

> 基于 [概览](../overview.md) 与 [降级与发射](../Lowering-Emit/Report.md) 继续追踪。快照 d903fdc；静态阅读。

## 1. 问题与概念

`csc` 与 `vbc` 是用户在命令行调用的编译器。每次都冷启动会带来明显开销，因此仓库还提供一个常驻的 **VBCSCompiler** 服务，让后续编译复用已加载的编译器组件。

## 2. 入口

| 入口 | 代码实体 | 证据 |
| --- | --- | --- |
| C# 命令行 | `src/Compilers/CSharp/csc/Program.cs` | 入口候选列表中的 `Program.cs` |
| VB 命令行 | `src/Compilers/VisualBasic/vbc/Program.cs` | 同上 |
| C# 编译器基类 | `CSharpCompiler` 的定义位于 `src/Compilers/CSharp/Portable/CommandLine` 目录附近（本次未定位其确切文件）；`CSharpCompilerServer` 继承它 | [CSharpCompilerServer.cs:16](../../../roslyn/src/Compilers/Server/VBCSCompiler/CSharpCompilerServer.cs#L16) |
| 服务端控制器 | `BuildServerController` | [BuildServerController.cs:23](../../../roslyn/src/Compilers/Server/VBCSCompiler/BuildServerController.cs#L23) |
| 服务端宿主 | `VBCSCompiler.cs` | `src/Compilers/Server/VBCSCompiler/VBCSCompiler.cs` |

命令行解析与参数到 `CSharpCompilationOptions` 的映射位于 `CommandLine/` 目录（Core 与 CSharp 各一份），本次未逐项核对参数表。

## 3. 运行机制

1. 客户端进程解析参数，构造与 IDE 相同的 `Compilation`，然后调用发射（见 [Lowering-Emit](../Lowering-Emit/Report.md)）。
2. 若启用构建服务器，客户端会先尝试连接已存在的 VBCSCompiler 进程；连接失败时回退为本地编译。`BuildServerConnectionTests.cs`（位于 `src/Compilers/Server/VBCSCompilerTests/`）说明了该连接逻辑存在独立测试。
3. 服务端控制器负责进程的生命周期与空闲管理（具体策略未逐行核对）。

推断：服务端与客户端共享编译器程序集，因此服务端不能替换编译器语义，只能复用进程内的加载与缓存。

## 4. 约束与边界行为

- 服务端是共享进程，编译请求之间的隔离依赖于每次请求独立的 `Compilation` 对象；本次未核对全局缓存的失效条件。
- 命令行与服务端是两条调用路径，修改参数语义时需要同时考虑两者。

## 5. 维护影响

- 修改命令行选项时，应同步检查 `src/Compilers/CSharp/Test/CommandLine` 等测试（见 [Tooling-Build-Test](../Tooling-Build-Test/Report.md)）。
- `src/Compilers/Rebuild` 与 `RebuildTest` 目录存在，用于确定性重建相关验证；本次仅确认目录存在，未分析其流程。

## 来源

- [CSharpCompilerServer.cs](../../../roslyn/src/Compilers/Server/VBCSCompiler/CSharpCompilerServer.cs)
- [BuildServerController.cs](../../../roslyn/src/Compilers/Server/VBCSCompiler/BuildServerController.cs)
- [csc Program.cs](../../../roslyn/src/Compilers/CSharp/csc/Program.cs)
