# GodModeAI2025/kimi-k3-in-c-macos

⭐ 17 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/GodModeAI2025/kimi-k3-in-c-macos) · 个人维护

**kimi-k3-in-c 的 macOS 移植包：补丁、安装器与离线校验**

将 FareedKhan-dev/kimi-k3-in-c 移植到 Apple Silicon 的补丁与安装器集合：上下文校验的补丁脚本按固定上游 commit 应用并逐行比对，install-macos.sh 克隆上游、移植、构建并测试，提供 BF16/MXFP4 点积的 NEON 原生路径与离线校验套件 validate.sh。不含模型权重（checkpoint 约 1.56 TB、打包 trunk 约 109 GB，需用户自行下载）；README 明确上游已于 2026 年 8 月合并自有 macOS 支持，并说明未在真实 Apple 硬件上测量。定位为私人的研究性与教学性项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上下文校验补丁：逐处精确匹配，偏差即中止，可重复应用
- install-macos.sh 一键克隆指定 commit、移植、构建并测试
- Apple Silicon 上 BF16/MXFP4 点积的 NEON 原生实现
- 离线校验套件与可复现的本地 release 归档构建

## 适用场景

- 在 Apple Silicon Mac 上从本地磁盘流式运行 Kimi K3 推理
- 研究该 C 推理引擎在 Darwin 上的移植改动细节
- 离线校验补丁与构建产物的完整性

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Dieses Paket portiert **FareedKhan-dev/kimi-k3-in-c** auf macOS: ein kontextgeprüfter
> L12: - `install-macos.sh`, der genau diesen Commit klont, portiert, baut und testet
> L13: - native NEON-Pfade für die BF16- und MXFP4-Dot-Products auf Apple Silicon

## 星数曲线

```mermaid
xychart-beta
    title "GodModeAI2025/kimi-k3-in-c-macos 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-12", "2026-12-24", "2026-12-27"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-11-28 14 → 2026-12-27 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a57cd6863628` · [字段定义](../../DATASET.md)*
