# nanguoyu/minirun-app

⭐ 75 · Swift · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/nanguoyu/minirun-app) · [官网](https://minirun.dev/) · 个人维护

**在 Mac/iPhone 上从 SSD 流式运行超大 LLM 的本地应用**

Minirun 是原生 macOS/iOS 应用，运行权重超出设备内存的开源模型：从外部 NVMe SSD 逐层读取路由器选中的专家权重，交给 MLX 计算后释放，用户预设内存预算且运行时不越界。支持从外部硬盘容器直接流式加载权重，下载前对照 Hugging Face 公布的文件树做摘要校验，提示词与回答不离开设备；提供解码速率、每 token 读取字节数等实时仪表。Mac 提供 dmg 安装包，iPhone/iPad 经 TestFlight 分发，也可用 Xcode 自行构建。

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

- 逐层流式读取 SSD 上选中的 MoE 专家权重，内存预算由用户设定
- Kimi K3（1.56 TB）可运行于 iPhone 16 Pro，DeepSeek V4 Flash（167 GB）可运行于 Mac 与手机
- 容器对照 Hugging Face 文件树校验，数据不离开设备
- 内置 Instruments 显示解码速率、读取量与预算占用

## 适用场景

- 在内存不足的 Mac 或 iPhone 上对话超大 MoE 模型
- 把模型权重放在外置 SSD 上随设备携带使用
- 本地隐私环境下运行开源模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: Minirun is a native macOS and iOS app that runs open models whose weights are
> L30: - **Bigger than memory.** Kimi K3 (2.8 T parameters, 1.56 TB on disk) runs on
> L88: **Mac.** Download Minirun.dmg,

## 星数曲线

```mermaid
xychart-beta
    title "nanguoyu/minirun-app 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-28", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 69 --> 76
    line [71, 70, 71, 73, 74, 75, 75]
```

2026-11-18 71 → 2026-12-17 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `db3fad1aa73f` · [字段定义](../../DATASET.md)*
