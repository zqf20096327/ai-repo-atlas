# thetinyfoundry/gpu-taxi-cloud

⭐ 14 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/thetinyfoundry/gpu-taxi-cloud) · 个人维护

**为 Unsloth 等 OpenAI 兼容应用提供自账户 Colab GPU 的本地地址**

桌面应用：在用户自己的 Google Colab 账户中启动所选 GPU，下载模型并以 llama.cpp 提供 OpenAI 兼容的本地地址（127.0.0.1:8091/v1），供 Unsloth 或任何 OpenAI 兼容应用连接。内置费用计量表、按闲置时间自动关机与消费上限，流量经 Colab 自带 SSH 通道而非公共端口。前提为 Colab 账户有正的计算单元余额，支持 Windows 安装包与 macOS/Linux 脚本；macOS/Linux 代码支持但未经测试，依赖 Google v1beta API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在用户自有 Colab 账户中开启 GPU，不回落到 T4
- 提供固定不变的本地 OpenAI 兼容地址，llama.cpp 经 SHA-256 校验下载
- 闲置自动关机与每程消费上限
- 免费笔记本模式可在 Colab 免费 T4 上直接试模型

## 适用场景

- 让本机 Unsloth 用上 Colab 付费 GPU
- 接入 Open WebUI 等任意 OpenAI 兼容应用
- 预算有限时计量并自动关停 GPU 控制花费

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: You pick a model and a GPU. The app turns the GPU on in **your own Colab account**, loads the model and gives Unslo
> L17: - Works with any OpenAI-compatible app, not only Unsloth
> L63: **Other apps**: use the same address, model `GPU Taxi Cloud`, any API key. For Open WebUI in Docker Desktop replace

## 星数曲线

```mermaid
xychart-beta
    title "thetinyfoundry/gpu-taxi-cloud 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 14, 14]
```

2026-12-31 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ce2284f4ad27` · [字段定义](../../DATASET.md)*
