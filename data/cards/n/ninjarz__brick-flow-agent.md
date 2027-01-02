# ninjarz/brick-flow-agent

⭐ 11 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ninjarz/brick-flow-agent) · [官网](https://ninjarz.github.io/brick-flow-agent/) · 个人维护 · 中文 README

**浏览器 3D 积木搭建工作台，可选 LLM 从提示/图片生成模型**

基于 React 与 Three.js 的浏览器内 3D 积木搭建工作台：可从资产库打开模型（如 6025 件乐高霍格沃茨城堡）查看与逐件编辑，提供分步 Build Manual 与 Stability Lab（模拟风、暴雨、地震下的结构表现）；支持乐高兼容件与 Minecraft 风格方块，可导入 JSON、LDraw/MPD、OBJ 文件。LLM 生成是可选功能：在 Config 填入 OpenAI 兼容端点、模型名与 API key 后，可从提示或参考图生成起始模型，另提供 agentic recipe 模式与本地 stdio MCP 目录。编辑器与内置模型无需账号或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内 3D 积木编辑，含 6025 件可编辑乐高模型
- Stability Lab 模拟风、暴雨、地震下的结构响应
- 支持导入 JSON、LDraw/MPD、OBJ 格式
- 可选 OpenAI 兼容端点生成，agentic recipe 由本地编译器装配

## 适用场景

- 在浏览器里打开并二次编辑乐高/LDraw 模型
- 用提示词或参考图生成积木搭建起点
- 按分步搭建手册学习装配并检验结构稳定性

## 场景标签

 · 领域:3D 工具/创意搭建

## 证据(README 行号)

> L22: The editor and built-in models are ready to use without an account or API key. For optional AI generation, open **C
> L17: 3. **Make something of your own.** Build with LEGO-compatible parts or Minecraft-style blocks, import a JSON, LDraw
> L3: A 3D brick-building workspace in your browser. Open a model and make it your own, build from scratch, or start with 

## 星数曲线

```mermaid
xychart-beta
    title "ninjarz/brick-flow-agent 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [12, 11, 11]
```

2026-12-26 12 → 2027-01-02 11（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7ba2b05cd937` · [字段定义](../../DATASET.md)*
