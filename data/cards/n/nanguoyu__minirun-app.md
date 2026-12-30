# nanguoyu/minirun-app

⭐ 78 · Swift · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/nanguoyu/minirun-app) · [官网](https://minirun.dev/) · 个人维护 · 中文 README

**在 Mac/iPhone 上以 SSD 流式读取权重运行超显存大模型的本地应用**

Minirun 是原生 macOS/iOS 应用，不整体加载模型，而是从外接 NVMe SSD 按层流式读取权重（MoE 仅读被路由选中的专家），经固定内存预算交给 MLX 计算后释放；预算由用户设定，无法兑现时拒绝启动。提供下载模型容器、按 Hugging Face 发布树校验文件、内存仪表（解码速率/每 token 读取字节）等功能，数据不离开设备。Mac 提供 dmg 安装包，iPhone/iPad 经 TestFlight 分发，模型权重许可独立于本仓库。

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

- SSD 流式读取权重，运行磁盘体积大于设备内存的模型（Kimi K3 1.56 TB 在 iPhone 16 Pro 上运行）
- 用户自设内存预算（Floor/Balanced/Generous/自定义），超预算拒绝运行
- 容器文件对照 Hugging Face 发布树做一次性校验
- 实时仪表：解码速率、每 token 读取字节、内存占用与存储流量

## 适用场景

- 在无高端 GPU 的 Mac/iPhone 上本地运行超大 MoE 模型对话
- 需要提示词与回答不出设备的私有本地推理
- 用外接 NVMe SSD 扩展可运行模型的体积上限

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: Minirun is a native macOS and iOS app that runs open models whose weights are
> L25: small, fixed set of buffers, hands them to MLX
> L41:  from that verified set. Prompts, answers and telemetry never leave the device.

## 星数曲线

```mermaid
xychart-beta
    title "nanguoyu/minirun-app 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-30"]
    y-axis "stars" 70 --> 79
    line [71, 73, 74, 75, 76, 78, 78]
```

2026-12-01 71 → 2026-12-30 78（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `72f4877f38b0` · [字段定义](../../DATASET.md)*
