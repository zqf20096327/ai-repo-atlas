# ruibin666/im-figure-importer

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/ruibin666/im-figure-importer) · 个人维护 · 中文 README

**Blender 扩展：导入 Genesis 角色并经 MCP 供 AI Agent 操控**

面向 Blender 5.3+ 的原生扩展，从本地自有授权的 IM ZIP 直接导入 Genesis 8/8.1/9 角色，提供实时 Morph 滑块塑形、DUF 预设与头身独立混合、1–4 级实时 HD（4 级约 415 万顶点）与 Metal/Vulkan GPU 预览。内置 MCP 服务可一键接入 Codex、Claude Desktop、Claude Code、Cursor 等客户端，提供 37 个工具供 Agent 执行测量、塑形、审阅与检查点回退；插件不含模型资产，仅支持自有授权 ZIP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读取自有授权的 IM ZIP，多代际 Genesis 素体原包直读与通道索引
- 1–4 级实时 HD 与基于 Metal/Vulkan 的 GPU 四级预览
- 内置 MCP 服务与 37 个工具，Agent 可测量、塑形、审阅与回退
- 中英文双语界面，跟随 Blender 语言设置切换

## 适用场景

- 在 Blender 中导入自有 Genesis 角色并实时调整体型比例
- 通过 AI Agent 对话式完成人体尺寸测量与目标容差评估
- 用 DUF 预设与混合器管理头身比例的多版本对比
- 利用检查点与历史记录回退塑形操作

## 场景标签

 · 领域:3D 建模/内容创作工具

## 证据(README 行号)

> L11: 面向 **Blender 5.3+** 的原生扩展：直接从本地原始 IM ZIP 导入 **Genesis 8 / 8.1（男女）** 与 **Genesis 9** 角色，支持实时 Morph 塑形、DUF 预设与头身独立混合、
> L25: - **内置 MCP 与 AI Agent 一键接入**：在插件偏好设置中一键接入 Codex、Claude Desktop、Claude Code 或 Cursor，自动发现本机端口、直接使用 Blender 自带 Python

## 星数曲线

```mermaid
xychart-beta
    title "ruibin666/im-figure-importer 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `089d26ab556b` · [字段定义](../../DATASET.md)*
