# nanguoyu/minirun-app

⭐ 78 · Swift · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/nanguoyu/minirun-app) · [官网](https://minirun.dev/) · 个人维护 · 中文 README

**在 Mac/iPhone 上流式运行超显存大模型的本地聊天应用**

原生 macOS/iOS 应用，通过从外接 NVMe SSD 按层流式读取模型权重、经固定内存缓冲交给 MLX，运行参数量远超设备内存的开放模型；内存预算由用户设定，运行时拒绝无法兑现的预算。提供模型容器下载、对 Hugging Face 发布树的摘要校验、解码速率等实时仪表，数据不离开设备。Mac 提供 dmg 安装包，iPhone/iPad 走 TestFlight，也可用 Xcode 自行构建。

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

- 从外接 SSD 流式读取权重，运行超过设备内存的模型（如 1.56 TB 的 Kimi K3）
- 用户自设内存预算（Floor/Balanced/Generous 或自定义数值）
- 容器文件对 Hugging Face 发布树做摘要校验后才可打开
- 实时仪表：解码速率、每 token 读取字节、内存占用与存储流量

## 适用场景

- 在没有大内存的 Mac 或 iPhone 上与超大 MoE 模型对话
- 希望本地推理、数据不离开设备的隐私场景
- 在内存预算内控制回复时长与对话长度

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L5:  Run models larger than memory.
> L22: Minirun is a native macOS and iOS app that runs open models whose weights are
> L30: - **Bigger than memory.** Kimi K3 (2.8 T parameters, 1.56 TB on disk) runs on

## 星数曲线

```mermaid
xychart-beta
    title "nanguoyu/minirun-app 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2027-01-02"]
    y-axis "stars" 70 --> 79
    line [71, 73, 74, 75, 76, 78, 78]
```

2026-12-04 71 → 2027-01-02 78（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `799e75d976b3` · [字段定义](../../DATASET.md)*
