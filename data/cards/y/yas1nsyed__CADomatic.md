# yas1nsyed/CADomatic

⭐ 35 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/yas1nsyed/CADomatic) · [官网](https://huggingface.co/spaces/Yas1n/CADomatic) · 个人维护

**从自然语言生成 FreeCAD 参数化 CAD 脚本的工具**

基于 Python 的工具，接收自然语言设计描述，由 LLM 生成使用 FreeCAD API 的可编辑参数化 .py 脚本，脚本在 FreeCAD 中运行生成 3D 模型并渲染预览图。每份脚本可修改长度、直径等参数以复用。v2.0 规划加入参考图像、相似度评分与 VLM 反馈回路。另有通过 FreeCAD MCP 服务器配合 Claude Code 的使用路线，该路线不依赖 Gemini API key。需预装 FreeCAD 并加入 PATH。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言输入生成可编辑参数化 FreeCAD Python 脚本
- 脚本使用 FreeCAD API 构建几何，支持版本控制与复用
- 提供 .mcp.json 与 freecad-model/freecad-verify 技能配合 Claude Code 使用
- 规划中的 v2.0 工作流含图像相似度评分与 VLM 反馈

## 适用场景

- 输入文字描述直接生成法兰、垫圈等参数化零件脚本
- 把 CAD 建模纳入版本控制与 CI 工作流
- 建立可按参数定制的零件代码库
- 通过 Claude Code 在已打开的 FreeCAD 中直接建模

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: CADomatic is a Python-based tool that generates editable parametric CAD scripts for FreeCAD. Instead of creating sta
> L28: 2. **LLM Processing** – The LLM generates a FreeCAD Python script.
> L29: 3. **Model Creation** – The script runs in **FreeCAD** (via CADomatic) to create a 3D model and render an image.

## 星数曲线

```mermaid
xychart-beta
    title "yas1nsyed/CADomatic 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-30 35 → 2026-12-09 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `407224e2f5ea` · [字段定义](../../DATASET.md)*
