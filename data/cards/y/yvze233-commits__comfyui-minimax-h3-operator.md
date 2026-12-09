# yvze233-commits/comfyui-minimax-h3-operator

⭐ 3 · JavaScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/yvze233-commits/comfyui-minimax-h3-operator) · 个人维护 · 中文 README

**供 AI Agent 操作 ComfyUI+MiniMax H3 自动制片短剧的技能**

一个零依赖的 Agent Skill（SKILL.md + Node.js 脚本），供 Antigravity / Claude Code / Codex 等 Agent 调用，自动化 ComfyUI + MiniMax H3（ref2va / AddGuide）的短剧生产流程：基于官方 8 组多帧模板构建加法工作流、执行 10 道确定性预检代码门、通过浏览器自动化提交与收片、用 ffmpeg 做真尾帧衔接与无损拼接。需 Node.js >= 18，核心脚本无需 npm install，内置 14 项自测；提交与收片环节依赖已部署的 ComfyUI 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 道确定性预检代码门，在消耗 GPU 前拦截 MiniMax H3 已知失败模式
- 支持最多 9 张 ref_images，提供场景锁定静机位（Mode A）与硬切多帧时间线（Mode B）两种生产模式
- ffmpeg 真尾帧像素级提取与无损多片段拼接
- 纯 Node.js（>=18）零外部依赖，内置 14 项确定性单元测试

## 适用场景

- 让 Claude Code 等 Agent 按六步 SOP 自动产出完整动画短剧
- 为对话镜头批量构建场景锁定静机位工作流
- 把已验收的 5 秒片段无损拼接成整段成片

## 场景标签

`浏览器自动化` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An end-to-end, zero-dependency Agent Skill for operating ComfyUI + MiniMax H3 (`ref2va` / `AddGuide`) to produce c
> L5: 面向各类 AI Agent（Antigravity / Claude Code / Codex 等）的 **ComfyUI + MiniMax H3 全自动短剧制片 Skill**。从纯加法工作流构建、10 道确定性代码预检门、浏览
> L31: 5. **Zero External Dependencies & Built-In Selftest (`scripts/selftest.mjs`)**

## 星数曲线

```mermaid
xychart-beta
    title "yvze233-commits/comfyui-minimax-h3-operator 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `5f89e8db68e3` · [字段定义](../../DATASET.md)*
