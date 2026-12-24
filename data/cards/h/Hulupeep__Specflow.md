# Hulupeep/Specflow

⭐ 27 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Hulupeep/Specflow) · 个人维护

**给编码代理加契约门禁与独立验证的开发者工具**

Specflow 是面向编码代理的可信度约束框架：代理负责产出变更，而验收由声明式契约、独立验证器与机械门禁决定，代理的自述、置信度或退出码不能作为通过依据。工作流按风险分级路由（测试/回归/契约/回放检查），运行记录、发现与历史保存在代理会话之外，支持 Claude Code 与 Codex 两种宿主，可经源码或 npm/marketplace 安装，以 Claude Code 插件形式提供命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代理产出与门禁验收分离：置信度/退出码不能成为门禁判定
- 独立验证器与跨模型 Duo 评审机制，运行历史存于会话外
- 按风险分级的工作路由：从测试与截图到数据库回放与 pgTAP 检查
- 支持源码 kit、npm 发布版与 Claude Code 插件三种安装路径

## 适用场景

- 让编码代理完成变更后由机械门禁核验验收证据
- 多切片开发中保持既有契约与验收检查不被绕过
- 代理/服务商更换时保留运行记录与未决发现

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Capability does not create authority.** Specflow is a trust harness for coding agents: agents produce changes; dec
> L11: Specflow carries a selected change from intent to evidence. It keeps the accepted scope, required checks, findings 
> L32: node specflow-kit/bin/specflow.js init /absolute/path/to/your-project --runtime codex

## 星数曲线

```mermaid
xychart-beta
    title "Hulupeep/Specflow 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-24"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-25 26 → 2026-12-24 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fba090a69953` · [字段定义](../../DATASET.md)*
