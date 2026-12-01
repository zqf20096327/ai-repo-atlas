# nanguoyu/minirun-app

⭐ 71 · Swift · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/nanguoyu/minirun-app) · [官网](https://minirun.dev/) · 个人维护 · 中文 README

**在 Mac 与 iPhone 上以 SSD 流式读取方式本地运行超大模型的应用**

Minirun 是 macOS 与 iOS 原生应用，以流式方式从外置 NVMe SSD 逐层读取模型权重（仅读取路由选中的专家），经固定内存预算交给 MLX 运行，使权重体积大于设备内存的模型也能运行；内存预算由用户设定，运行时不超出该预算。应用对文件做 Hugging Face 发布树摘要校验后才读取，提示与回答不离开设备，并提供解码速率等实时仪表。模型以 Hugging Face 检查点的字节保真重打包形式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 从外置 NVMe SSD 流式读取权重，运行大于内存的模型（Kimi K3 1.56 TB 在 iPhone 16 Pro 上运行）
- 用户设定内存预算（Floor/Balanced/Generous 或自定义），各预算下回答字节一致
- 文件先对 Hugging Face 发布树做摘要校验，数据不离开设备
- 实时显示解码速率、每 token 读取字节与内存占用

## 适用场景

- 在没有大内存的 Mac 或 iPhone 上本地运行超大 MoE 模型对话
- 数据敏感场景下完全离线地使用本地模型
- 用外置 SSD 存放和管理多个模型容器并校验完整性

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: Minirun is a native macOS and iOS app that runs open models whose weights are
> L25: small, fixed set of buffers, hands them to MLX
> L41:  from that verified set. Prompts, answers and telemetry never leave the device.

## 星数曲线

```mermaid
xychart-beta
    title "nanguoyu/minirun-app 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-28", "2026-12-01"]
    y-axis "stars" 63 --> 72
    line [64, 66, 67, 69, 70, 71, 70, 71, 71]
```

2026-10-29 64 → 2026-12-01 71（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `64dc6cbc8369` · [字段定义](../../DATASET.md)*
