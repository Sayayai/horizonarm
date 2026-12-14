# horizonarm

基于上游 [horizon-rust/horizon](https://github.com/horizon-rust/horizon) 的自定义补丁与 Linux（AMD64 / ARM64）自动化构建仓库，提供开服二进制包与原生 Mod SDK 分发。

## 核心内容

1. **提高玩家发包速率，适配高速打印（[`patches/printer-fix.patch`](patches/printer-fix.patch)）**
   - 将单 Tick 发包处理上限 `PACKETS_PER_TICK` 从 `400` 提升至 `5000`，避免 Litematica Printer 等高频发包场景下的队列积压。
   - 解除动作包（`Attack`、`PlayerAction`、`UseItem`、`UseItemOn`、`Interact`）对后续移动包的按 Tick 阻塞。
   - 允许同一客户端 Tick 内多次位置更新以最新位置为准，避免高速操作时触发 `invalid_player_movement` 被踢出。

2. **编译 ARM64 无头客户端 SDK**
   - 构建 `linux-arm64` 客户端 SDK 切片及无头套件，用于开发 ARM 服务端模组、ARM 客户端模组以及无头自动化测试。

3. **编译 AMD64 与 ARM64 服务端及服务端 SDK**
   - 构建 `linux-x86_64` 与 `linux-arm64` 专用服务端标准包（`horizon-engine`、`horizon-server`、`horizon-ctl`、`horizon-prepare`）与 `-server` SDK 切片，用于直接开服及服务端模组开发。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| [`upstream.lock`](upstream.lock) | 锁定的上游仓库、分支与提交 SHA |
| [`patches/`](patches/) | 下游自定义补丁（构建时按文件名顺序自动应用） |
| [`scripts/apply-patches.sh`](scripts/apply-patches.sh) | 将 `patches/*.patch` 应用到上游源码树 |
| [`scripts/build-binaries.sh`](scripts/build-binaries.sh) | 编译并打包专用服务端与无头客户端二进制 |
| [`scripts/build-sdk.sh`](scripts/build-sdk.sh) | 构建并打包原生 Mod SDK 切片（含 `--server` / `--client`） |
| [`scripts/fetch-sdk.sh`](scripts/fetch-sdk.sh) | 从 GitHub Release 拉取、校验并解压对应架构的 Mod SDK |
| [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) | 手动触发同步上游最新提交到 `upstream.lock` 并自动构建 |
| [`.github/workflows/build-arm64.yml`](.github/workflows/build-arm64.yml) | 编译 AMD64 / ARM64 二进制与 SDK，生成 `sdk.json` 并发布 Release |
| [`自动化测试.md`](自动化测试.md) | 无头模式（`--headless`）、离屏模式（`--offscreen`）与 MCP 自动化测试指南 |

## 使用方式

### 拉取预编译 Mod SDK

```bash
./scripts/fetch-sdk.sh Sayayai/horizonarm latest .horizon/sdk aarch64
# 或 x86_64
./scripts/fetch-sdk.sh Sayayai/horizonarm latest .horizon/sdk x86_64
```

拉取后可在模组的 `Cargo.toml` 中引用：

```toml
horizon-mod-api = { path = ".horizon/sdk/api/crates/horizon-mod-api" }
```

### 同步上游与云端构建（手动 / API 触发）

云端构建**不会**因普通 `push` 或合并 PR 自动触发，仅在你手动或通过 API 触发时运行：

- **GitHub 页面手动触发**：
  - 运行 **同步上游 Horizon 代码**（`sync-upstream.yml`）：自动检查 `horizon-rust/horizon` 最新提交、预检 `patches/` 是否冲突、更新 `upstream.lock` 并触发完整编译与 Release 发布。
  - 或运行 **编译 Horizon Linux (AMD64 + ARM64 + 原生 Mod SDK)**（`build-arm64.yml`）：可自定义架构、SDK 切片与是否发布 Release。
- **GitHub REST API 触发**（需具备 `Actions: Read and write` 权限的 PAT）：
  ```bash
  # 方式 1：workflow_dispatch（检查上游更新，有新提交则同步并编译；force_build 设为 true 可强制重编）
  curl -X POST \
    -H "Accept: application/vnd.github+json" \
    -H "Authorization: Bearer <YOUR_GITHUB_TOKEN>" \
    https://api.github.com/repos/Sayayai/horizonarm/actions/workflows/sync-upstream.yml/dispatches \
    -d '{"ref":"main","inputs":{"force_build":"false"}}'

  # 方式 2：repository_dispatch（Webhook 事件：sync-upstream 或 force-build）
  curl -X POST \
    -H "Accept: application/vnd.github+json" \
    -H "Authorization: Bearer <YOUR_GITHUB_TOKEN>" \
    https://api.github.com/repos/Sayayai/horizonarm/dispatches \
    -d '{"event_type":"sync-upstream"}'

  # 方式 3：gh CLI 一行触发
  gh workflow run sync-upstream.yml -R Sayayai/horizonarm
  ```

### 本地应用补丁与编译

```bash
# 1. 拉取上游源码并应用补丁
git clone --depth 1 https://github.com/horizon-rust/horizon.git upstream
./scripts/apply-patches.sh upstream patches

# 2. 编译当前架构服务端与无头二进制
./scripts/build-binaries.sh upstream dist/binaries

# 3. 编译当前架构 SDK 切片（--server 或 --client）
./scripts/build-sdk.sh upstream dist/sdk --server
```

## 自动化测试

关于无头客户端联机测试、离屏 UI 测试与 AI Agent（MCP）驱动流程，请参阅 [`自动化测试.md`](自动化测试.md)。