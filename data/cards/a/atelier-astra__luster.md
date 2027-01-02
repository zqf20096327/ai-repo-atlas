# atelier-astra/luster

⭐ 4 · Swift · MIT · 推送 2026-12-19 · [GitHub](https://github.com/atelier-astra/luster) · [官网](https://atelier-astra.github.io/luster/) · 个人维护

**给 macOS 用户的系统清理器：清理磁盘、开发者缓存与本地 LLM 残留**

基于 Swift 6/SwiftUI 的原生 macOS 系统清理工具，含五个模块：Smart Care 缓存清理、Space Lens APFS 存储树图与 SHA-256 重复文件查找、Developer Junk（Docker/Podman 清理、本地 LLM 孤儿权重检测、工具链与构建缓存清理）、应用卸载与 LaunchAgent 管理、Mach/IOKit 实时监控与 TCP 端口查看。通过 Homebrew cask 或 DMG 安装，macOS 14.0+，ad-hoc 签名需手动解除 Gatekeeper 隔离，清理默认进废纸篓并支持 ⌘Z 撤销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APFS 存储树图分析器与精确 SHA-256 重复文件查找
- Docker/Podman 检查与一键清理，支持 Docker Desktop/OrbStack/Colima/Rancher Desktop
- Ollama OCI 清单依赖图检测孤儿 blob，识别 HuggingFace/MLX 不完整下载与 GGUF 权重
- libproc 进程与 TCP 端口遥测，约 2ms 采样

## 适用场景

- 清理 macOS 上的浏览器缓存、日志与崩溃报告
- 回收 Docker/Podman 镜像与卷占用的磁盘空间
- 删除本地 LLM 下载中断的残留权重文件
- 可视化查看磁盘空间分布与监听端口

## 场景标签

 · 领域:系统工具/macOS 实用工具

## 证据(README 行号)

> L5: **Luster** is a native macOS system cleaner, visual storage treemap, exact duplicate finder, Docker & local LLM prun
> L52: 3. **Developer Junk (`⌘3`)** — Built for real Mac engineers & local-AI workflows:
> L54:  - **Local LLM Models & Dead Weights Inspector**: Native Ollama OCI manifest dependency graph detecting orphaned bl

## 星数曲线

```mermaid
xychart-beta
    title "atelier-astra/luster 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `496538248722` · [字段定义](../../DATASET.md)*
