# 远程进程（ServiceHub）

> 基于 [工作区对象模型](../Workspaces/Report.md) 继续追踪。快照 d903fdc；静态阅读。

## 1. 问题与概念

Visual Studio 中的代码分析可能很重，直接放在 IDE 进程中会影响响应性。Roslyn 因此提供把部分工作放到 **远程进程（ServiceHub）** 中执行的机制：客户端把解决方案内容（资产，assets）按校验和同步到远程进程，远程进程保有自己的解决方案缓存，并执行语义类功能。

## 2. 代码实体

| 角色 | 代码实体 | 证据 |
| --- | --- | --- |
| 客户端抽象 | `RemoteHostClient`，内部抽象类 | [RemoteHostClient.cs:18](../../../roslyn/src/Workspaces/Core/Portable/Remote/RemoteHostClient.cs#L18) |
| ServiceHub 实现 | `ServiceHubRemoteHostClient`，sealed 分部类 | [ServiceHubRemoteHostClient.cs:16](../../../roslyn/src/Workspaces/Remote/Core/ServiceHubRemoteHostClient.cs#L16) |
| 服务连接 | `RemoteServiceConnection<TService>` | [RemoteServiceConnection.cs:15](../../../roslyn/src/Workspaces/Core/Portable/Remote/RemoteServiceConnection.cs#L15) |
| 客户端资产提供 | `SolutionAssetProvider` | [SolutionAssetProvider.cs:18](../../../roslyn/src/Workspaces/Remote/Core/SolutionAssetProvider.cs#L18) |
| 远程工作区管理 | `RemoteWorkspaceManager` | [RemoteWorkspaceManager.cs:22](../../../roslyn/src/Workspaces/Remote/ServiceHub/Host/RemoteWorkspaceManager.cs#L22) |
| 远程资产读取 | `AssetProvider` | [AssetProvider.cs:22](../../../roslyn/src/Workspaces/Remote/ServiceHub/Host/AssetProvider.cs#L22) |
| 远程进程入口 | `ServiceHub.CoreComponents/Program.cs` | 入口候选列表 |

远程工作区相关文件位于 `src/Workspaces/Remote/ServiceHub/Host/`：`RemoteWorkspace.cs`、`RemoteWorkspace.SolutionCreator.cs`、`RemoteWorkspace.InFlightSolution.cs`、`RemoteSolutionCache.cs`、`SolutionAssetCache.cs`、`SolutionAssetSource.cs`。

## 3. 远程服务清单

`src/Workspaces/Remote/ServiceHub/Services/` 下每个目录基本对应一类 IDE 能力，例如 `SemanticClassification`、`SymbolFinder`、`Renamer`、`EditAndContinue`、`SourceGeneration`、`FindUsages`、`NavigateToSearch`、`ValueTracking` 等，另有 `AssetSynchronization` 与 `BrokeredServiceBase.cs` 作为公共基础。具体数量以目录为准，本次未逐一计数。

## 4. 运行机制

1. 客户端通过 `RemoteHostClient` 获取服务连接（`RemoteServiceConnection<TService>` 封装对远程服务的调用）。
2. 远程端收到请求时，需要的解决方案内容通过 `AssetProvider` 从客户端拉取。`SolutionAssetCache` 与 `RemoteSolutionCache` 缓存已拉取的资产，避免重复传输。
3. 资产以校验和标识（checksum），与 Workspaces 中的 `*_Checksum.cs` 文件一致；这是两端识别"同一份内容"的依据。

推断：`RemoteWorkspace.InFlightSolution.cs` 用于处理同步尚未完成时的解决方案，但本次未核对其等待与取消语义。

## 5. 约束与边界行为

- 远程进程并不持有 IDE 的全部状态；任何依赖 UI 线程或宿主内存的功能都需要显式设计为远程服务或留在客户端。
- 资产同步的正确性依赖两端的校验和算法一致（见 [Workspaces](../Workspaces/Report.md) 中的 checksum 分部类）。

## 6. 维护影响

- 新增远程能力通常需要：在 `ServiceHub/Services` 添加服务实现，在 `Core/Portable/Remote` 添加客户端入口，并在 `ServiceHubRemoteHostClient` 的调用路径中注册。
- 修改资产的序列化格式会同时影响客户端与远程端，应作为协议变更处理。

## 来源

- [RemoteHostClient.cs](../../../roslyn/src/Workspaces/Core/Portable/Remote/RemoteHostClient.cs)
- [ServiceHubRemoteHostClient.cs](../../../roslyn/src/Workspaces/Remote/Core/ServiceHubRemoteHostClient.cs)
- [RemoteWorkspaceManager.cs](../../../roslyn/src/Workspaces/Remote/ServiceHub/Host/RemoteWorkspaceManager.cs)
- [AssetProvider.cs](../../../roslyn/src/Workspaces/Remote/ServiceHub/Host/AssetProvider.cs)
