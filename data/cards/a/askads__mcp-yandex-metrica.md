# askads/mcp-yandex-metrica

⭐ 12 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/askads/mcp-yandex-metrica) · [官网](https://www.npmjs.com/package/mcp-yandex-metrica) · 组织维护

**将 AI 应用接入 Yandex Metrica 网站分析的 MCP server**

一个 TypeScript 编写的 MCP server，通过 npx 运行，无需单独安装包。提供 8 个工具：读取计数器、目标与报告（访问量、用户、来源、设备、转化）、连接/断开访问以及一个通用 API 查询。支持在对话内直接完成 Yandex OAuth 登录（PKCE，一次性码 10 分钟有效），无需预先创建令牌或编辑配置；常规工具只读，任意 POST/DELETE 需 confirmWrite=true。要求 Node.js 20+，默认发送匿名遥测（可用环境变量关闭）。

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

- 8 个工具：计数器、目标、报告、连接管理及通用 API 查询
- 对话内 OAuth 连接（PKCE），令牌本地存储，无需预创建令牌
- 常规工具只读；写操作需 confirmWrite=true 确认
- 通过环境变量支持 CI 与自定义 OAuth 应用配置

## 适用场景

- 在 Claude/Cursor/Codex 中用自然语言查询网站流量来源
- 询问转化目标的完成情况与变化趋势
- 检查 Yandex Metrica 报告是否使用了抽样数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Яндекс Метрика MCP
> L8: **Яндекс Метрика MCP** подключает AI-приложение к веб-аналитике сайта. Спросите на естественном языке, откуда приход
> L42: Нужен Node.js 20 или новее. Сервер запускается через `npx`, поэтому отдельно устанавливать пакет не требуется.

## 星数曲线

```mermaid
xychart-beta
    title "askads/mcp-yandex-metrica 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-11-29 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1d35e374581c` · [字段定义](../../DATASET.md)*
