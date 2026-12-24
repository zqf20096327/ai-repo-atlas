# d3d0n/better-lavka-mcp

⭐ 51 · Python · GPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/d3d0n/better-lavka-mcp) · [官网](https://pypi.org/project/better-lavka-mcp/) · 个人维护

**让 AI 助手代用户下单 Yandex Lavka（乌兹别克斯坦）生鲜的 MCP 服务器**

面向乌兹别克斯坦 Yandex Lavka 的 MCP 服务器：连接 Claude、Codex、OpenCode 等 MCP 客户端后，助手可搜索商品、填购物车并下单。提供 19 个工具，覆盖搜索/目录/购物车/下单/订单追踪/取消、QR 扫码登录、优惠券与 Plus 积分预览、俄哈 storefront 浏览。会话与状态存本地，输出带短三词 id；不处理卡号，API 未公开文档。需 uv 运行，未支持定时配送与现金支付。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个动词+名词命名工具：搜索、购物车、下单、追踪、取消
- QR 扫码登录一次，地址与卡片可记忆
- 3 词短 id 代替 44 位 hex，节省 token（约 5 对 23）
- RU/KZ storefront 可浏览搜索（通过环境变量切换）

## 适用场景

- 对助手说"repeat my last order"复购上单
- 贴入菜谱让助手一键凑齐食材
- 让助手查询商品价格、折扣与营养成分

## 场景标签

 · 领域:电商/生活服务工具

## 证据(README 行号)

> L23: An MCP server for Yandex Lavka in Uzbekistan. Connect it to Claude, Codex, OpenCode or any other MCP client, and yo
> L99: Nineteen tools with plain verb + noun names, so the assistant picks the right one on the first try.

## 星数曲线

```mermaid
xychart-beta
    title "d3d0n/better-lavka-mcp 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-24"]
    y-axis "stars" 50 --> 60
    line [58, 59, 58, 57, 55, 54, 53, 52, 51, 51]
```

2026-11-25 58 → 2026-12-24 51（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ec8287379036` · [字段定义](../../DATASET.md)*
