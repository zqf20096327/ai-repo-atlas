# 2slides/mcp-2slides

⭐ 36 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/2slides/mcp-2slides) · [官网](https://2slides.com) · 组织维护

**把 2slides 的 PPT 生成工具通过 MCP 暴露给 AI 客户端**

该仓库提供 2slides.com 的 MCP 服务器封装，以托管 Streamable HTTP 端点与本地 stdio（npx 包）两种方式接入，向 MCP 客户端暴露 10 个工具：按主题生成 PPT、按参考图生成定制幻灯片、添加 AI 配音、导出 ZIP（页面图+音频+转写），以及检索 20,000+ 真实已发布幻灯片结构的 Slide References（需 Pro 订阅）。认证支持 OAuth 登录或 API key，调用消耗账户 credits。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 MCP 工具：主题 PPT、参考图风格幻灯片、AI 配音、ZIP 导出
- 托管 Streamable HTTP 端点与本地 stdio 包双接入方式
- OAuth（PKCE、动态客户端注册）与 API key 两种认证
- Slide References 提供 20,000+ 已审核真实幻灯片的结构检索（Pro 订阅）

## 适用场景

- 在 Claude Code 等 MCP 客户端中让 agent 生成演示文稿
- 按参考图风格批量产出定制设计幻灯片
- 为已生成的幻灯片添加单人/双人 AI 旁白配音
- 检索真实财报/路演幻灯片的版式与叙事结构作参考

## 场景标签

 · 领域:演示文稿生成/MCP 工具服务

## 证据(README 行号)

> L5: Expose 2slides.com tools to MCP clients: generate PowerPoint decks
> L23: 2slides runs a hosted **Streamable HTTP** MCP endpoint, and also ships this **stdio**
> L24: package. Both expose the same 10 tools against the same account and the same credits.

## 星数曲线

```mermaid
xychart-beta
    title "2slides/mcp-2slides 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-19", "2026-12-22"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-23 34 → 2026-12-22 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1ed17309347a` · [字段定义](../../DATASET.md)*
