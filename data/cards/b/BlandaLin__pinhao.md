# BlandaLin/pinhao

⭐ 8 · JavaScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/BlandaLin/pinhao) · [官网](https://blandalin.github.io/pinhao/) · 个人维护 · 中文 README

**给游戏汉化者的 Windows 工作台：提取、AI 翻译校对、做独立成品**

面向游戏汉化制作者的 Windows 桌面工作台，将文字提取、技术调查、AI 翻译校对与成品构建整合在同一项目流程中。内置 20 家服务商预设，支持 OpenAI 兼容接口与 Anthropic 原生协议，本地服务可免密钥直连；用户自备云端或本地模型 API。支持 RPG Maker、Ren'Py、Godot、Unity 等引擎的解析回写，译文与人物用语卡保存在本地 SQLite，成品为独立游戏目录。当前版本处于公测，复杂插件与加密资源仍在改进范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 20 家模型服务商预设，本地服务（Ollama/LM Studio/vLLM）免密钥直连
- 支持 RPG Maker、Ren'Py、Godot、Unity 等引擎的提取、回写与独立成品构建
- 自动沉淀带原句证据的人物用语卡，支持沿用旧版译文
- 请求记录本地 SQLite 账本，支持任务限额与断流续跑

## 适用场景

- 为 RPG Maker 或 Ren'Py 游戏制作可独立运行的汉化版
- 用自己连接的云端或本地模型批量翻译并校对游戏文本
- 游戏更新后核验并沿用旧版译文，避免从头重翻

## 场景标签

 · 领域:游戏/本地化工具

## 证据(README 行号)

> L7:  Windows 游戏翻译工作台：提取文字、AI 翻译与校对、字体设置、独立成品。
> L33: - **制作独立汉化版。** 导入游戏，一键连接自己的云端或本地模型，完成翻译、校对与构建。成品是独立游戏目录，游玩时无需运行拼好。
> L51: 2. **在“设置”连接模型。** 内置国内、国际与本地共 **20 家服务商预设**（支持 OpenAI 兼容与 **Anthropic Claude 原生协议**），填入密钥即可一键**获取模型**；本地服务（Ollama /

## 星数曲线

```mermaid
xychart-beta
    title "BlandaLin/pinhao 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12", "2026-12-13"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-03 6 → 2026-12-13 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `fadf6de36fdf` · [字段定义](../../DATASET.md)*
