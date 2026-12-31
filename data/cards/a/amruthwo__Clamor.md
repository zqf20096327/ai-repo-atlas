# amruthwo/Clamor

⭐ 18 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/amruthwo/Clamor) · 个人维护

**把局域网内闲置设备组成集群，合跑单机跑不动的 AI 模型**

Clamor 将网络中的闲置电脑和手机组成 swarm：把大语言模型的层级按各设备内存切分，工作沿设备环逐台传递以生成文本，数据留在本地网络。提供群聊/私聊界面、设备能力测量（muster）与模型匹配预测、模型目录与一键下载、MCP 工具调用、OpenAI 兼容 API、角色权限管理，以及基于测速反馈的自调优（Molt，开发中）。提供桌面安装包、Android 应用和 clamor-node 命令行。限制：模型切分后生成速度受最慢设备与网络限制，每秒仅数词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 模型层级跨设备切分的环形流水线推理（ggml 引擎）
- 测量各设备速度/内存/网络后预测可运行模型及速度
- OpenAI 兼容 API、MCP 工具调用与嵌入模型长文档检索
- 提供 Flatpak/.deb/.rpm/AppImage、Windows、macOS 与 Android 应用

## 适用场景

- 用家里多台闲置设备合跑内存装不下的大模型
- 局域网内家庭成员共享本地模型聊天且数据不出门
- 给编码助手等应用通过本地 API 接入自建模型

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L21: Clamor lets those machines team up. Start it on one computer, join the others with one command, and they work like
> L45: - **Connect your apps**: Clamor speaks OpenAI's API, so coding assistants, chat apps and scripts can use your
> L93: |**Models**|Llama 3.x, Qwen2.5-Qwen4 (including mixtures of experts), Gemma 3 and 4, gpt-oss, Mistral Small, Devstr

## 星数曲线

```mermaid
xychart-beta
    title "amruthwo/Clamor 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-18", "2026-12-31"]
    y-axis "stars" 13 --> 19
    line [14, 15, 17, 18, 18]
```

2026-12-02 14 → 2026-12-31 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `ba6902ac696f` · [字段定义](../../DATASET.md)*
