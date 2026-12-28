# nexu-io/motion-anything

⭐ 1,225 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nexu-io/motion-anything) · [官网](https://open-design.ai/studio/motion) · 组织维护 · 中文 README

**面向前端/动效开发者的对话式网页动效生成与编辑引擎**

本地优先、聊天驱动的动效引擎：一句话生成动画页面与发布视频，并在运行中的页面上按组件编辑动效，支持 4 种触发器、13 种动效动词、弹簧缓动与 6 轨关键帧编辑器。由 8 个编码代理 CLI 或 BYOK 直连 API 驱动，密钥留在本机；内置 403 条动效配方（含 avoid_when 与克制预算字段），可导出 JSON/CSS/React/Lottie/MP4/GIF 及可移植 SKILL.md。零 npm 依赖，需 Node 18+ 与至少一个代理引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在运行页面按组件编辑动效并写回文件，含关键帧编辑器与触发器
- 403 条配方库，每条带 intent_keywords、avoid_when、restraint 字段
- 8 个编码代理 CLI 自动检测，BYOK 直连 Anthropic/OpenAI/Google API
- 导出 JSON/CSS/React/Lottie/MP4/GIF 与可移植 SKILL.md，零 npm 依赖

## 适用场景

- 一句话生成带动效的落地页并逐组件微调动画
- 制作产品发布视频并在浏览器内导出 MP4/GIF
- 把动效配方导出为 SKILL.md 供代理复用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: > **Describe the feeling — your AI ships the animation.** The agentic motion layer: a local-first, chat-native motio
> L109:  Engines — bring the agent you already pay for. 8 CLIs auto-detected on your PATH, plus BYOK for direct Anthropic 
> L118: 1. **AI-generated pages are dead ends** — you can generate a landing page, but tweaking its motion means re-rollin

## 星数曲线

```mermaid
xychart-beta
    title "nexu-io/motion-anything 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1128 --> 1233
    line [1136, 1139, 1143, 1145, 1151, 1155, 1157, 1160, 1170, 1174, 1177, 1179, 1180, 1182, 1186, 1190, 1194, 1196, 1201, 1204, 1213, 1216, 1221, 1225, 1225]
```

2026-11-29 1,136 → 2026-12-28 1,225（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `841dd4e19d4f` · [字段定义](../../DATASET.md)*
