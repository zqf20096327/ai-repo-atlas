# nanguoyu/minirun-app

⭐ 71 · Swift · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/nanguoyu/minirun-app) · [官网](https://minirun.dev/) · 个人维护 · 中文 README

**在 Mac/iPhone 上运行超出内存的开源大模型**

Minirun 是原生 macOS/iOS 应用，通过从外接 NVMe SSD 按层流式读取模型权重——只读取 router 选中的专家——进入固定大小缓冲区，交给 MLX 而不拷贝，使权重远大于设备内存的开源模型可运行；内存占用量由用户预设预算约束，运行时拒绝无法兑现的预算。支持 Mac dmg 安装与 TestFlight 分发，也可 Xcode 从源码构建。限制：需外接 NVMe SSD 与 USB4/雷电线缆，iPhone 需带供电 dock；README 注明解码速度随设备与预算差异显著。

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

- 流式读取 SSD 权重，运行超出设备内存的模型（Kimi K3 2.8T 在 iPhone 16 Pro 上运行）
- 用户可设定内存预算，运行时拒绝无法兑现的预算
- 运行前按 Hugging Face 发布树做文件摘要校验，提示与遥测不离开设备
- 实时仪表显示解码速率、每 token 读取字节与预算占用

## 适用场景

- 在 iPhone 或低内存 Mac 上与超大开源模型对话
- 本地运行模型，数据不出设备
- 在外接 SSD 上存放和管理模型容器并校验文件

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: Minirun is a native macOS and iOS app that runs open models whose weights are
> L25: small, fixed set of buffers, hands them to MLX
> L30: - **Bigger than memory.** Kimi K3 (2.8 T parameters, 1.56 TB on disk) runs on

## 星数曲线

```mermaid
xychart-beta
    title "nanguoyu/minirun-app 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-28", "2026-12-07"]
    y-axis "stars" 63 --> 72
    line [64, 66, 67, 69, 70, 71, 70, 71, 71]
```

2026-11-07 64 → 2026-12-07 71（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1a6dcb917ba1` · [字段定义](../../DATASET.md)*
