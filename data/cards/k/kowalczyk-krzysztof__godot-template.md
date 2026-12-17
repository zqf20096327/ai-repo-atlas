# kowalczyk-krzysztof/godot-template

⭐ 3 · GDScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kowalczyk-krzysztof/godot-template) · 个人维护

**供 AI agent 驱动开发使用的 Godot 4 项目模板**

一个通用的 Godot 4 项目模板仓库：通过 .godot-version 固定引擎版本，setup.sh 完成元数据填写并安装 pre-push 钩子，tools/validate.sh 校验引擎、导入、测试与模板各系统。模板基线含主场景外壳、音频管理器、HUD 基础组件与 SteamPipe 构建文件。面向用 AI agent 协助开发游戏的场景，提供 tools/agent_map.sh 按关键词定位负责区域与对应技能，并附带 godot-nodes-scenes、godot-gdscript 等技能说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定 Godot 引擎版本并提供 setup.sh 初始化流程
- tools/validate.sh 多阶段校验与 CI（ubuntu-latest）联动
- agent_map.sh 按关键词定位开发区域与对应 agent 技能
- GDScript 基线：主场景、音频管理器、HUD 组件、SteamPipe 构建文件

## 适用场景

- 以 AI agent 协助的方式从模板起步开发 Godot 游戏
- 需要固定引擎版本并统一团队校验流程的项目脚手架
- 按系统区域组织代码并自动更新架构索引的项目结构管理

## 场景标签

 · 领域:游戏开发/工程脚手架

## 证据(README 行号)

> L3: A general-purpose Godot 4 project shell. It pins the engine release in
> L58: For AI-assisted work, `tools/agent_map.sh <keyword>` finds the owning area and primary skill. Use `tools/test.sh --

## 星数曲线

```mermaid
xychart-beta
    title "kowalczyk-krzysztof/godot-template 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `af2681852168` · [字段定义](../../DATASET.md)*
