# vavo/comfyui-codex

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vavo/comfyui-codex) · [官网](https://vavak.xyz) · 个人维护

**教 Codex 操作 ComfyUI 的技能插件：安装、修复、建工作流**

以 Codex 插件形式发布的本地技能包：入口为一个 `comfyui` skill（SKILL.md），按任务路由到本地参考文件，覆盖 ComfyUI 安装路径选择、ComfyUI-Manager 与自定义节点管理、Server API/Cloud API 集成、工作流 JSON 编写与修补、模型选型与提示词调参、错误排查。附只读诊断脚本（comfy_probe.py、workflow_lint.py 等 7 个）与离线测试夹具；插件本身不安装 ComfyUI，主张优先读取用户运行时证据而非泛泛建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 skill 入口按任务路由到精简参考文件以控制上下文预算
- 7 个只读诊断脚本：服务器探测、工作流 lint、模型审计、错误解释等
- 覆盖 ComfyUI 安装路径、Manager/自定义节点、API 集成与工作流修补
- agent-safe 工作流封装（prompt/seed/width/image 等友好参数）

## 适用场景

- 让 Codex 帮我选择并完成适合本机的 ComfyUI 安装
- 调试无法运行的 ComfyUI 工作流并定位缺失节点
- 为 agent 自动化打包 API 格式的 ComfyUI 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: `comfyui-codex` is a local Codex plugin that teaches Codex how to work with ComfyUI in a practical way: installation
> L77: - **One Codex skill**: `comfyui`, with concise routing and operational rules.
> L78: - **Local Knowledge Pack**: compact references for install paths, Manager/custom nodes, endpoints, canvas/interface

## 星数曲线

```mermaid
xychart-beta
    title "vavo/comfyui-codex 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-12-25 17 → 2026-12-31 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `77e6772b5c46` · [字段定义](../../DATASET.md)*
