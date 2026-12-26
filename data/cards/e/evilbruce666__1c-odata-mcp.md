# evilbruce666/1c-odata-mcp

⭐ 77 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/evilbruce666/1c-odata-mcp) · [官网](https://1c.homeio.ru/) · 个人维护

**通过 OData 把 1C 数据库接入 MCP 客户端的只读优先连接器**

运行在本机的 MCP 服务器，通过 1C:Enterprise 标准的已发布 OData 接口让 Claude Desktop、ChatGPT(Codex)、Cursor、VS Code、LM Studio/Ollama 等客户端查询 1C 会计、贸易、零售与综合自动化等配置的数据。提供 102 个工具（48 读取 + 54 写入），默认只读，写入需 READ_ONLY=false 与库级 ODATA_WRITABLE 两个独立开关，且写入前强制预览并按 operationId 确认。1C 侧无需安装扩展或修改配置，仅需发布 OData；数字由 1C 计算，模型负责转述。依赖 Node.js 22+，以 npx 一行配置接入，另提供 HTTP+token 方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 102 个 MCP 工具，按 read/write 前缀命名，全部声明 outputSchema
- 默认只读，写入需两个独立开关且默认先预览、按 operationId 确认
- 自动识别 1C 配置类型，按配置提供适配工具
- 内置 4 个只读 MCP prompts 场景（晨报/月结/销售分析/对账单）

## 适用场景

- 在 Claude Desktop 里用自然语言查询应收款、门店库存等 1C 数据
- 让 AI 助手检查月结前的未过账凭证与红字余额
- 通过预览确认方式由 AI 创建仓库、销售、采购单据
- 用 Ollama 本地模型查询 1C，数据不出内网

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Подключите ИИ к своей 1С без изменения конфигурации.** Это MCP-сервер: он запускается у вас на компьютере и даёт
> L116: MCP-клиент (Claude, Codex, Cursor…) ⇄ stdio ⇄ 1c-odata-mcp на вашем компьютере ⇄ HTTPS, OData ⇄ ваша база 1С

## 星数曲线

```mermaid
xychart-beta
    title "evilbruce666/1c-odata-mcp 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 54 --> 79
    line [56, 60, 61, 62, 63, 65, 67, 68, 69, 70, 71, 73, 75, 76, 77, 77]
```

2026-11-27 56 → 2026-12-26 77（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `80e2f6d64208` · [字段定义](../../DATASET.md)*
