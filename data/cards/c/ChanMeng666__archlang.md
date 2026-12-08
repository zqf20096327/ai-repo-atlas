# ChanMeng666/archlang

⭐ 323 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**把户型图当代码写的 DSL，AI 生成源码并编译出图纸**

ArchLang 是一个 MIT 开源的户型领域专用语言（DSL），将 `.arch` 文本源码编译为带尺寸标注的 SVG/DXF/PDF/PNG 图纸，并做 lint 与几何校验（如房间可达性、开洞是否落墙），错误带代码与修复建议；同文本逐字节可复现，`impact` 可显示改动影响范围。设计为 LLM 可写：提供给编码 agent 的 skills、MCP 服务器（本地与托管）、ChatGPT 应用与浏览器 Playground。限制：不做 BIM/IFFC、不输出报建图、不读图像。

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

- `.arch` 文本编译为 SVG/DXF/PDF/PNG，逐字节可复现
- 几何校验与 lint：不可达房间、脱墙开洞报错并给修复建议
- 提供 MCP 服务器、agent skills 与 `context` 命令供 AI 写源码
- 独立 archlang-3d 包从同一源文件挤出 3D 预览并做一致性检查

## 适用场景

- 让编码 agent 根据文字需求生成带尺寸的户型图
- 改动一个数字后精确重绘并验证其余部分未变
- 在浏览器 Playground 中浏览示例户型并即时编辑

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L24: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6 --> 339
    line [33, 34, 35, 36, 38, 64, 81, 83, 86, 88, 89, 90, 91, 92, 95, 96, 101, 116, 154, 286, 302, 312, 312]
```

2026-11-08 33 → 2026-12-08 312（+279）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d0adcf71da35` · [字段定义](../../DATASET.md)*
