# yuantongkang/modao-d2c

⭐ 3 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yuantongkang/modao-d2c) · 个人维护 · 中文 README

**给前端开发者与 AI Agent 的墨刀设计稿导出 CLI 与 MCP 服务**

面向设计交接场景的命令行工具：通过墨刀分享链接与画板 ID，导出整板 PNG、JSX/CSS（支持 React/Vue/HTML）、图层树、设计规范、SVG/多倍率切图与版本差异。渲染默认走纯 Go 路径，无需启动浏览器；生成代码需访问墨刀服务。内置标准 MCP 服务（stdio 与 Streamable HTTP 两种传输），可在 Codex、Claude Code、Cursor 等客户端中调用采稿工具。首次登录需独立 Chrome 窗口；支持离线缓存读取与批量采稿断点续传。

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

- 内置 MCP 服务，提供 10 个工具，支持 stdio 与 Streamable HTTP 传输
- 纯 Go 渲染 PNG，默认路径无需浏览器，提供性能基准数据
- 支持设计规范提取、多倍率切图、SVG 导出与版本 diff
- 批量采稿支持 YAML 清单、--dry-run 与断点续采

## 适用场景

- 从墨刀分享链接导出画板 PNG、切图与设计规范供前端实现参考
- 让 AI Agent 通过 MCP 读取图层树与设计规范生成组件代码
- 对比同一画板两个版本的结构、样式与文案差异
- 定期批量复核多个画板并断点续采

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: `modao-d2c` 提供命令行与内置 MCP 服务（支持 `stdio` 和 `Streamable HTTP`）。通过墨刀分享链接和画板 ID，可将整板 PNG、JSX/CSS、图层树与设计规范导出到同一目录，供前端开发者核对
> L170: `modao-d2c mcp` 内置标准 Model Context Protocol 服务，支持 `stdio`（默认）和 `Streamable HTTP` 两种传输方式，可在 Codex、Claude Code、Curso

## 星数曲线

```mermaid
xychart-beta
    title "yuantongkang/modao-d2c 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a6920d3862f0` · [字段定义](../../DATASET.md)*
