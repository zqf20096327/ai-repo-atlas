# baitouwuya/vrm-avatar-factory-skill

⭐ 6 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/baitouwuya/vrm-avatar-factory-skill) · [官网](https://baitouwuya.github.io/vrm-avatar-factory-skill/) · 个人维护 · 中文 README

**给 AI 编程助手用的 VRM 1.0 角色端到端生产技能**

一套渐进式披露（Progressive-Disclosure）的 Agent Skill，供 Antigravity、Claude Code、Codex、Cursor 等 AI 编程助手调用，把 2D 角色立绘或已有 VRM 素体经 VRoid 塑形、Tripo 生成、Blender 蒙皮与 V5 长裙物理、MToon 1.0 三渲二、重导入 QA 门禁到 Warudo 录制的 Stage 0–4 流水线转化为可直接使用的 VRM 1.0 模型。依赖 Blender、Python、Node.js 等外部工具，macOS 因 Warudo 缺席无法完成 Stage 4。另附单文件离线交互手册与安装包下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stage 0–4 流水线脚本：素体塑形、生成、蒙皮、物理、三渲二、QA、录制
- Fresh-Import 独立 QA 门禁，输出缺陷诊断板并硬拦截发布
- skirt_physics.py 等确定性脚本沉淀几何与物理不变量
- 单文件离线工程手册，支持浏览器零网络打开与一键下载 Skill 安装包

## 适用场景

- 让 Claude Code 等 AI 编程助手按规范把 2D 立绘转成 VRM 1.0 模型
- 为 Warudo/Unity/VSeeFace 准备可直接上线的虚拟形象
- 对已有 VRM 素体做换装并跑 QA 审计

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L44: `vrm-avatar-factory` 是一套专为 AI 编程助手（Antigravity、Claude Code、Codex、Cursor 等）设计的**渐进式披露（Progressive-Disclosure）生产技能**：
> L46: 整条流水线打通了 **VRoid 素体塑形 → Tripo 模块化生成 → Blender 精准贴合与权重蒙皮 → V5 SpringBone 物理 → MToon 1.0 三渲二与裙底贴图清洗 → 独立重导入硬门禁 QA → W

## 星数曲线

```mermaid
xychart-beta
    title "baitouwuya/vrm-avatar-factory-skill 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-14", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-05 3 → 2026-12-31 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7e3213bced95` · [字段定义](../../DATASET.md)*
