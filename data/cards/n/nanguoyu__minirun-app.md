# nanguoyu/minirun-app

⭐ 78 · Swift · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/nanguoyu/minirun-app) · [官网](https://minirun.dev/) · 个人维护 · 中文 README

**在 Mac/iPhone 上以 SSD 流式读取方式本地运行超内存大模型的聊天应用**

Minirun 是原生 macOS/iOS 应用，通过从外部 NVMe SSD 按层流式读取模型权重（仅读取 router 选中的专家）到固定缓冲区，使权重体积远超设备内存的模型也能运行；用户先设定内存预算，运行时拒绝无法兑现的预算。容器文件对照 Hugging Face 发布树做摘要校验后才打开，提示与遥测不出设备。提供解码速率、每 token 读取字节等实时仪表。分发方式为 Mac 的 DMG 安装包、iOS/iPadOS 的 TestFlight，也可用 Xcode 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从外部 NVMe SSD 流式读取权重，运行大于设备内存的模型（Kimi K3 1.56 TB 在 iPhone 16 Pro 上运行）
- 运行前自定的内存预算，运行时拒绝无法兑现的预算
- 容器文件对照 Hugging Face 发布树做一次摘要校验，提示与遥测不出设备
- 实时显示解码速率、每 token 读取字节与预算占用

## 适用场景

- 在外接 SSD 上存放大模型容器，在 iPhone 或 Mac 本地聊天
- 按设备内存设定预算运行超出内存的 MoE 模型
- 需要提示词与数据不离开设备的本地推理场景

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L22: Minirun is a native macOS and iOS app that runs open models whose weights are
> L6: Weights stream from your SSD through a memory budget you set. Free, local, on Mac, iPhone and iPad.
> L129: 4. **Chat.** New chat, pick the model, pick a budget, send.

## 星数曲线

```mermaid
xychart-beta
    title "nanguoyu/minirun-app 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-31"]
    y-axis "stars" 70 --> 79
    line [71, 73, 74, 75, 76, 78, 78]
```

2026-12-02 71 → 2026-12-31 78（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3512bd96733e` · [字段定义](../../DATASET.md)*
