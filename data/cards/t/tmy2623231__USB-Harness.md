# tmy2623231/USB-Harness

⭐ 20 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tmy2623231/USB-Harness) · 个人维护 · 中文 README

**装进 U 盘的免安装 AI 助手，多台电脑即插即用**

deepseek-harness 的便携式变体，将 LLM Web UI 与 agent 打包进 U 盘：内置便携 Node.js 与预置依赖，不写注册表、不改 PATH，宿主机无需安装 Node/npm/Python。提供 Web 界面与命令模式两种外壳，数据随盘存放，支持任意 OpenAI 兼容网关（Ollama/百炼/OpenRouter/vLLM），禁用官方 DeepSeek 通道。默认监听 3080 端口带 token 围栏，密钥明文落盘需自行加密。适合需在多台电脑间切换或离线/内网使用的开发者与学生。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置便携 Node.js 运行时，免安装、宿主机零依赖
- Web 界面与 headless 命令模式共用同一 agent
- 支持 OpenAI 兼容网关：Ollama/百炼/OpenRouter/vLLM
- NTFS/exFAT/FAT32 原生兼容，国内镜像优先

## 适用场景

- 把 AI 助手装在 U 盘里在多台电脑间切换使用
- 离线或内网环境下运行 LLM agent
- 不想在宿主机安装 Node/Python 环境时使用 agent

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: > **一句话**：把 deepseek-harness 装进一个 **U 盘**——插上即用，免安装、零宿主机污染、数据随盘，支持任意 **OpenAI 兼容网关**（Ollama / 百炼 / OpenRouter / vLL
> L17: - **免安装便携运行时**：内置便携 Node.js 24.23.0 + 预置依赖，不写注册表、不改 PATH，宿主机无需 Node/npm/Python。
> L26: **适合谁**：不想折腾环境、需要在多台电脑间切换、离线/内网使用，或希望把 AI 能力带在 U 盘里的开发者与学生。

## 星数曲线

```mermaid
xychart-beta
    title "tmy2623231/USB-Harness 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-21"]
    y-axis "stars" 13 --> 21
    line [15, 14, 15, 17, 18, 19, 20, 20]
```

2026-11-22 15 → 2026-12-21 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `add7c9d324c2` · [字段定义](../../DATASET.md)*
