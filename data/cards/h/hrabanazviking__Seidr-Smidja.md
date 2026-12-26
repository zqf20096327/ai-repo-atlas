# hrabanazviking/Seidr-Smidja

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/hrabanazviking/Seidr-Smidja) · 个人维护

**让 AI Agent 通过 MCP/CLI/API 自动生成 VRM 虚拟形象**

面向 AI Agent 的无头 VRM 形象生成工具：Agent 提交 YAML 规格描述身高、比例、发型、服装、表情与许可元数据，工具加载 VRoid Studio 基础模板、无头运行 Blender 应用参数化修改、按 VRChat 与 VTube Studio 合规规则校验、渲染预览图并返回 .vrm 文件。提供四种接入方式：MCP、CLI、REST 与 Hermes/OpenClaw/Claude Code 技能清单。另含通过 Tailscale 驱动远端 VRoid Studio GUI 会话的自动化路径。无人类图形界面；仅面向 VRM 生态，不处理非 VRM 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YAML 规格驱动的无头 Blender 生成管线，输出 VRChat/VTube Studio 合规的 .vrm
- 每轮生成附带多视角渲染预览图，供 Agent 视觉反馈迭代
- 四种接入通道：MCP、CLI、REST、Agent 技能清单
- 可通过 Tailscale 加密通道驱动另一台机器上的 VRoid Studio 会话（截图/点击/键入/导出）

## 适用场景

- 让 AI Agent 自动生成并迭代 VRM 虚拟形象
- 为 VTuber/VRChat 工作流做批量合规校验与导出
- 在无图形界面的环境下程序化操作 VRoid Studio

## 场景标签

 · 领域:3D 内容生成/Agent 工具

## 证据(README 行号)

> L15: **Seiðr-Smiðja** (Seething-Forge) is a headless, programmatic forge that lets AI agents — Hermes, OpenClaw, Claude 
> L27: Third, the forge speaks through four doors — MCP (Mjöll), CLI (Rúnstafr), REST (Straumur), and skill manifests for 
> L31: - **Not a human GUI tool.** There is no user interface for clicking. All access is programmatic and agent-driven. I

## 星数曲线

```mermaid
xychart-beta
    title "hrabanazviking/Seidr-Smidja 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 26 --> 32
    line [27, 28, 30, 31, 31]
```

2026-11-27 27 → 2026-12-26 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dffd44ac65c5` · [字段定义](../../DATASET.md)*
