# Ilhamyildiz62/make-mcp

⭐ 579 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Ilhamyildiz62/make-mcp) · [官网](https://ilhamyildiz62.github.io/make-mcp/) · 个人维护

**面向 Windows 开发者的 MCP 服务器构建工具集**

面向在 Windows 10/11 上为客户端搭建 Model Context Protocol 服务器的后端/集成工程师的工具集：提供从普通 JSON 工具定义生成带类型注解的工具 schema 的编辑器与预览、stdio 传输的帧级调试检查器、资源路由重叠与缺失处理器的审计视图，以及 `mcpmake init` 脚手架生成配置与 manifest，最终导出 manifest 与编译后 schema 供交付。MIT 许可，v1.0，以参考页形式提供文档站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从普通 JSON 工具定义生成带类型的工具 schema，带客户端视角预览
- stdio 传输检查器逐帧排查 tool call 请求与处理器行为
- 路由审计视图列出资源模式重叠与无处理器条目
- mcpmake init 脚手架生成配置与 manifest，支持 git 驱动工作流

## 适用场景

- 为客户把内部工具暴露给 AI 助手时搭建 MCP 服务器
- 调试客户端发来 tool call 却无响应的问题
- 交付前检查资源路由重叠并导出部署包

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Make Mcp - MCP server, tool schema generation, stdio transport, resource routing, Windows desktop
> L19: A backend engineer at a small integrations consultancy, two years on Make Mcp, wiring Model Context Protocol server
> L31: `mcpmake init` scaffolds the config and a manifest; I keep the manifest in git and let it drive everything else. Th

## 星数曲线

```mermaid
xychart-beta
    title "Ilhamyildiz62/make-mcp 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 632
    line [42, 182, 264, 375, 433, 494, 569, 579, 579]
```

2026-12-24 42 → 2027-01-02 579（+537）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `951ff5e66fd6` · [字段定义](../../DATASET.md)*
