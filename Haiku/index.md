# Roslyn-Digest 索引

快照：`dotnet/roslyn` d903fdc5a432e872d34fcd8501a0e3be259d7f20，分析日期 2026-12-15。

## 页面树

- [概览（overview）](overview.md)：用途、主数据流、模块地图与分层。
- 编译器核心
  - [语法与解析](Syntax/Report.md)：红绿语法树、词法器与解析器。
  - [绑定、符号与语义模型](Binding/Report.md)：`BinderFactory`、符号、绑定树、`SemanticModel`。
  - [降级、代码生成与发射](Lowering-Emit/Report.md)：`MethodCompiler` 流水线、`LocalRewriter`、`CodeGenerator`、发射。
  - [分析器驱动与源生成器](Analyzers/Report.md)：`AnalyzerDriver`、诊断分析器、修复与重构扩展点。
  - [编译器进程与命令行](CompilerHost/Report.md)：`csc`/`vbc`、VBCSCompiler 常驻服务。
- IDE 基础设施
  - [工作区对象模型](Workspaces/Report.md)：`Solution` 不可变快照、宿主服务、MEF 导出。
  - [远程进程（ServiceHub）](Remote/Report.md)：资产同步与远程服务。
  - [IDE 功能](Features/Report.md)：补全、重构、修复等功能的组织与接入。
  - [语言服务器（LSP）](LanguageServer/Report.md)：启动、服务容器与请求处理器。
- 工程
  - [生成工具、工程脚本与测试组织](Tooling-Build-Test/Report.md)：生成器、`global.json`、`eng/`、测试目录。

## 推荐阅读顺序

初学者建议按以下顺序阅读，每一步都依赖前一步的概念：

1. [概览](overview.md)，建立"快照、不可变、红绿树、MEF"四个基本概念。
2. [语法与解析](Syntax/Report.md)，理解源码如何变成树。
3. [绑定、符号与语义模型](Binding/Report.md)，理解名字与类型如何解析。
4. [降级、代码生成与发射](Lowering-Emit/Report.md)，理解从语义树到 IL 的过程。
5. [工作区对象模型](Workspaces/Report.md)，理解 IDE 如何在不可变快照上工作。
6. 按兴趣选读：[分析器驱动](Analyzers/Report.md)、[远程进程](Remote/Report.md)、[IDE 功能](Features/Report.md)、[语言服务器](LanguageServer/Report.md)、[编译器进程](CompilerHost/Report.md)。
7. [生成工具与测试组织](Tooling-Build-Test/Report.md)，在动手修改前阅读。

## 按问题查阅

| 问题 | 入口 |
| --- | --- |
| 修改语法怎么做？ | [语法与解析](Syntax/Report.md) § 5，再看 [生成工具](Tooling-Build-Test/Report.md) § 6 |
| 方法体经过哪些步骤？ | [降级与发射](Lowering-Emit/Report.md) § 3 |
| 为什么修改 `Solution` 不影响旧对象？ | [工作区对象模型](Workspaces/Report.md) § 2 |
| 新增快速修复放在哪里？ | [IDE 功能](Features/Report.md) § 5 |
| LSP 请求如何分发？ | [语言服务器](LanguageServer/Report.md) § 4 |
| 远程进程如何拿到解决方案内容？ | [远程进程](Remote/Report.md) § 4 |

## 术语与审计

- [术语表（glossary）](glossary.md)：项目内概念、缩写与定位。
- [审计记录（audit）](audit.md)：覆盖范围、已验证锚点、未核对事项与限制。

## 覆盖限制

本文档是静态阅读产物（grep 与文件查看的抽样），未编译、未运行测试或发射，也未执行生成器。Razor、VisualStudio、ExpressionEvaluator、Interactive、Scripting 等子系统只做结构性提及。具体限制见 [audit.md](audit.md)。
