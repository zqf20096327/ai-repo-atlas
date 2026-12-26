# nddipiazza/robos

⭐ 13 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/nddipiazza/robos) · 个人维护

**基于知识图谱的开源桌面应用套件，AI 功能可选**

一套 Electron 桌面应用套件，包含 POS、汽修、家庭财务、影音播放、eLearning、游戏、智能家居工具与开发者套件，全部描述在知识图谱 KGraph 上；应用可原样使用、通过描述修改或由 agent 生成新应用并以测试为验证。AI 复用产物（代码、图节点、技能、测试），应用内 AI 功能可选，接入用户已有 agent（Claude Code、Codex、Copilot、Gemini CLI 或本地 Ollama），构建后可脱离 AI 运行。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有应用共享一个知识图谱（KGraph），含 SHACL 校验与 kgraph CLI
- AI 功能可选，复用用户已有 agent（Claude Code/Codex/Copilot/Gemini CLI/本地 Ollama）
- 提供 agent 技能库与 MCP 服务器及路由器
- 提供 Windows EXE、Ubuntu .deb、AppImage、macOS DMG 及可选 QEMU/KVM appliance 镜像

## 适用场景

- 替代付费的商业桌面应用（POS、家庭财务等）
- 通过自然语言描述定制或生成新应用
- 在自己的项目中使用 RobOS 的 agent 技能与 MCP 服务器

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: RobOS is one open-source app suite built to replace the apps you pay for, one at a time, all on one knowledge graph 
> L5: RobOS also keeps and reuses what AI makes (code, graph nodes, skills and tests), so each new app needs less AI. Buil

## 星数曲线

```mermaid
xychart-beta
    title "nddipiazza/robos 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-21 12 → 2026-12-26 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `25e294736b38` · [字段定义](../../DATASET.md)*
