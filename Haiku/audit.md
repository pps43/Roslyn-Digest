# 审计记录

快照：`dotnet/roslyn` d903fdc5a432e872d34fcd8501a0e3be259d7f20（工作区无未提交变更，克隆后未修改源码）。分析日期 2026-12-15。

## 1. 覆盖范围

| 计划主题 | 状态 | 说明 |
| --- | --- | --- |
| 语法与解析 | 已覆盖（抽样） | 红绿树、词法器、解析器基类；未逐个核对生成文件与手写文件的边界 |
| 绑定与语义模型 | 已覆盖（抽样） | `CSharpCompilation.GetBinder`、`BinderFactory`；未追踪具体绑定器链 |
| 降级与发射 | 已覆盖（抽样） | `MethodCompiler` 的代表性路径；未覆盖所有分支 |
| 分析器驱动与源生成器 | 已覆盖（结构） | 驱动类与分部文件；未运行分析器 |
| 编译器进程 | 已覆盖（结构） | csc/vbc 与 VBCSCompiler 入口；参数表未逐项核对 |
| 工作区对象模型 | 已覆盖（抽样） | `Solution`、`SolutionState`、MEF 导出；缓存失效未核对 |
| 远程进程 | 已覆盖（结构） | 客户端与远程端的主要类型；并发与取消语义未核对 |
| IDE 功能 | 已覆盖（结构） | 目录分组与扩展点；单个功能未展开 |
| 语言服务器 | 已覆盖（抽样） | `Program.cs` 启动流程、`LspServices`、一个处理器示例 |
| 生成工具与测试组织 | 已覆盖（结构） | 生成器目录、`global.json`、测试目录；未执行生成或测试 |
| Razor、VisualStudio、ExpressionEvaluator、Interactive、Scripting | 未覆盖 | 仅在概览中提及存在 |
| VB 编译器的绑定与降级 | 未覆盖 | 仅确认 `Syntax.xml` 与生成物存在 |

## 2. 正向核对

计划中的每个主题都在报告中出现，且各报告的"来源"段列出了所引用的文件。未覆盖主题已在概览与索引中标注。

## 3. 反向核对（从目录独立盘点）

从 `src/` 顶层目录独立盘点：`Analyzers`、`CodeStyle`、`Compilers`、`Dependencies`、`Deployment`、`EditorFeatures`、`ExpressionEvaluator`、`Features`、`Interactive`、`LanguageServer`、`NuGet`、`ProjectData`、`Razor`、`RoslynAnalyzers`、`RoslynSdk`、`Scripting`、`Setup`、`Test`、`Tools`、`VisualStudio`、`Workspaces`。

- 已在报告中覆盖：`Compilers`、`Analyzers`、`CodeStyle`、`Features`、`LanguageServer`、`Workspaces`、`Tools`（生成器部分）、`Test`（仅结构）。
- 仅在概览中提及：`EditorFeatures`、`ExpressionEvaluator`、`Interactive`、`Scripting`、`VisualStudio`、`Razor`、`RoslynAnalyzers`、`RoslynSdk`、`ProjectData`、`NuGet`、`Setup`、`Deployment`、`Dependencies`。这些目录未进入源码级分析。

## 4. 机械检查

- 链接与行号：由脚本检查所有相对链接的目标文件存在，且 `#L` 行号不超过目标文件行数。结果见第 6 节。
- 命令：本次未执行任何构建、测试、生成或分析器命令。所有命令仅以仓库中的脚本与配置文件为依据。
- 占位符：报告中无待补充字段，所有未知项均以"未核对"或"推断"明确标注。

## 5. 对抗性检查

以下结论是最容易出错的，已降低语气或标为推断：

- 红节点的子节点"按需创建"：标注为推断，未核对 `GetNodeSlot`。
- 绑定"按需进行"：标注为推断，未核对缓存策略。
- `FlowAnalysisPass` 等阶段的先后：仅描述代表性路径，并说明存在多个 `GenerateMethodBody` 调用点。
- `ExternalAccess` 的用途：按名称推断，已在术语表注明。
- `global.json` 的 `rollForward` 影响：标注为推断。

## 6. 已验证的锚点

以下锚点经 `grep`/`sed` 直接核对，在报告中使用：

- `GreenNode.cs:21`、`SyntaxNode.cs:27,29`、`SyntaxTree.cs:22`、`Lexer.cs:71`、`LanguageParser.cs:20`、`SyntaxParser.cs:19`、`AbstractLexer.cs:12`
- `CSharpCompilation.cs:44,2721-2723,3663`、`BinderFactory.cs:16,109,124`、`Compilation.cs:2521,2711`、`SemanticModel.cs:37`
- `MethodCompiler.cs:1055,1151,1512,1636,1670`、`CodeGenerator.cs:141`
- `AnalyzerDriver.cs:28,2430`、`DiagnosticAnalyzer.cs:13`
- `Solution.cs:27,366,382`、`SolutionState.cs:36`、`ProjectState.cs:26`、`DocumentState.cs:22`、`Workspace.cs:37`、`MefHostServices.cs:18`、`SyntaxGenerator.cs:33`、`CSharpSyntaxGenerator.cs:31`
- `CodeFixProvider.cs:17`、`CodeRefactoringProvider.cs:17`、`CSharpOrganizeImportsService.cs:15`
- `RemoteHostClient.cs:18`、`ServiceHubRemoteHostClient.cs:16`、`RemoteServiceConnection.cs:15`、`RemoteWorkspaceManager.cs:22`、`AssetProvider.cs:22`、`SolutionAssetProvider.cs:18`
- `LanguageServer Program.cs:29,39,43-53,63,126,138`、`RoslynLanguageServer.cs:23`、`LspServices.cs:20`、`GoToDefinitionHandler.cs:18`、`AbstractGoToDefinitionHandler.cs:20`
- `CSharpCompilerServer.cs:16`、`BuildServerController.cs:23`
- `GrammarGenerator.cs`（语法文法生成，无固定行号锚点）、`global.json` 配置段
- `Compilation.cs:2521` 与 `2711` 的方法签名

## 7. 已知限制与未决问题

- 本次为静态阅读，未编译、未运行测试，因此对运行时行为的描述均为代码推断。
- 每个模块只抽样核对了少数代码路径；绑定、降级、IDE 功能的大部分细节未展开。
- 仓库中的 `.github/memory/` 与 `.github/instructions/` 文件被视为线索（仓库自述的架构与约定），未作为行为证据使用；其中的个别表述（如 `eng/common` 的同步机制）未独立核对。
- `repo_profile` 的统计包含测试、Razor 子树与生成代码，因此"757 万行"不代表编译器核心规模。
- 术语表中"同名异义"一节仅列出两个例子，未穷举。
