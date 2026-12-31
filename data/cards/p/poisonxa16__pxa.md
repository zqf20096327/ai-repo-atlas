# poisonxa16/pxa

⭐ 149 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/poisonxa16/pxa) · [官网](https://pxanetwork.com) · 个人维护

**在旧款 NVIDIA 显卡上本地运行大模型的推理引擎与应用**

面向消费级与数据中心旧款 NVIDIA 显卡（Tesla P100/V100、GTX 10 系、RTX 20–40 系）的本地 LLM 推理引擎，附带浏览器版控制界面 PXA Control：一键下载模型并按显卡自动选参，支持自有量化格式（PXQ/PXQN/PXQS）及常规 GGUF 文件，双卡并行，长上下文持久化，通过 OpenAI 兼容端口接入编码工具与聊天应用。文档与插件 API 为 MIT，程序本体为编译二进制，需 driver 570 以上；仅支持 NVIDIA，RTX 50 尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Tesla V100/P100 等旧卡上运行 35B 模型，附公开测速表
- 浏览器版 PXA Control 一键下载模型并按显卡自动配置
- OpenAI 兼容 API 端口，接入编码工具、编辑器与聊天应用
- 支持常规 GGUF 与自有 PXQ/PXQN/PXQS 格式，内置编码器

## 适用场景

- 让手头的 Tesla P100/V100 或 GTX 10 系显卡跑 35B 大模型
- 在本地对整本书或代码库提问并定位到文件与行
- 为编码工具和编辑器接一个本地 OpenAI 兼容接口
- 单张 16GB 卡上进行超长上下文对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run a 35B model on one used graphics card, at 76 to 200 tokens a second.** You read about 5 a second. PXA is a fre
> L74: **3. Use it.** Chat right there, or point your tools at `http://127.0.0.1:8080/v1`. It speaks the OpenAI API, so co
> L100: - **Works with your tools.** An OpenAI-compatible port, a free plugin for OpenCode, and a Connect page with the li

## 星数曲线

```mermaid
xychart-beta
    title "poisonxa16/pxa 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 143 --> 150
    line [144, 146, 149]
```

2026-12-28 144 → 2026-12-31 149（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `67e7fc30ee08` · [字段定义](../../DATASET.md)*
