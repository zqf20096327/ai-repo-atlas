# nanguoyu/minirun-app

⭐ 76 · Swift · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/nanguoyu/minirun-app) · [官网](https://minirun.dev/) · 个人维护

**在 Mac/iPhone 上流式运行超内存大模型的本地客户端**

原生 macOS/iOS 应用：模型权重不整体载入内存，而是按层、按路由选中的专家从外置 NVMe SSD 流式读入固定缓冲区，交给 MLX 运行后释放；用户预先设定内存预算，运行时无法满足预算则拒绝启动。支持文件校验（对照 Hugging Face 发布树）、本地对话、解码速率等实时仪表。分发方式为 Mac dmg 安装包与 iOS TestFlight，也可用 Xcode 从源码构建；要求 Apple silicon、macOS/iOS 26 及外置 SSD。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 SSD 流式读取权重，运行大于内存的 MoE 模型（Kimi K3 1.56 TB 在 iPhone 16 Pro 上运行）
- 用户自设内存预算，运行时拒绝无法兑现的预算
- 容器对照 Hugging Face 发布树校验，提示与遥测不出设备
- 实时仪表：解码速率、每 token 读取字节、预算占用

## 适用场景

- 在手机上本地运行超大 MoE 模型进行对话
- 不联网、不上传数据地试用 DeepSeek/Kimi/Qwen 等开源模型
- 在 Apple silicon 设备上按内存预算控制模型驻留

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L22: Minirun is a native macOS and iOS app that runs open models whose weights are
> L25: small, fixed set of buffers, hands them to MLX

## 星数曲线

```mermaid
xychart-beta
    title "nanguoyu/minirun-app 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-28", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 69 --> 77
    line [71, 70, 71, 73, 74, 75, 76, 76]
```

2026-11-21 71 → 2026-12-20 76（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7d31ce32244d` · [字段定义](../../DATASET.md)*
