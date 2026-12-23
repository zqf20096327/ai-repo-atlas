# chenx5452321/ysm-ai-engine

⭐ 82 · Python · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/chenx5452321/ysm-ai-engine) · 个人维护 · 中文 README

**供 AI Agent 用纯 Python 代码程序化生成 Minecraft YSM 模型的引擎**

面向 AI 编程助手（Antigravity、Claude Code、Cursor、Codex 等）的开源 Minecraft Yes Steve Model (YSM) 研发框架，让 AI 无需打开 Blockbench 图形界面即可完成建模全流程：三视图定量分析、程序化体素建模与 UV 自动装箱、零 GPU 的 SSAO 离线软渲染与 50/50 叠图自检、WebGL2 浏览器实时预览、YSM 2.6.0 合规校验，并一键打包 .zip 与 .bbmodel。内置 prompts/AGENT_GUIDE.md 与 SKILL.md 供 Agent 读取，README 另给出驱动该工作流的 LLM 选型实测参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从三视图分析到校验打包的端到端程序化建模流水线（6 个 CLI 命令）
- 纯 NumPy + PIL 的零 GPU SSAO 软渲染器与 50/50 叠图对齐自检
- 零第三方 JS 库的 WebGL2 浏览器 3D 预览台，支持 .zip/.bbmodel 拖拽
- 内置 Agent 协作规范 prompts/AGENT_GUIDE.md 与 SKILL.md

## 适用场景

- 让 AI 编程助手根据角色三视图直接生成可导入 Minecraft 的 YSM 模型
- 不开 Blockbench，用 Python 脚本批量建模并做合规校验
- 浏览器实时预览并逐骨骼调整 YSM 模型姿态与动画

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: **YSM AI Engine** 是一套面向 AI 编程助手（Antigravity、Claude Code、Cursor、Codex 等）及程序化建模工作流的开源 **Minecraft Yes Steve Model (YS
> L57: |**🤖 AI Agent 协作规范** `prompts/`|内置 `prompts/AGENT_GUIDE.md` 与 `prompts/SKILL.md`，让 AI 直接掌握 Bedrock 旋转正负号、独立眼部图层、分层片
> L61: 环境要求：**Python 3.9+**（仅需轻量依赖 `numpy` 与 `pillow`）。

## 星数曲线

```mermaid
xychart-beta
    title "chenx5452321/ysm-ai-engine 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 87
    line [23, 35, 44, 45, 50, 53, 56, 57, 58, 60, 62, 64, 66, 67, 68, 72, 74, 77, 78, 79, 81, 82, 82]
```

2026-11-24 23 → 2026-12-23 82（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `7d05d91ac4e3` · [字段定义](../../DATASET.md)*
