# LastSearch-HQ/lastsearch

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/LastSearch-HQ/lastsearch) · [官网](https://lastsearch.ai) · 个人维护

**为 AI agent 提供带引用与置信度的联网搜索与事实验证服务**

LastSearch 提供 agent 用的验证与检索基础设施：核心 verify 接口将 agent 待执行的声明与用户自带文档（文本/CSV/PDF/JSON）及网络对照，返回 verified/contradicted/partial/unverifiable 判定与出处引文，并给出 allow/correct/escalate/block 决策。同一调用以 REST、Python SDK 与 MCP 工具三种形式提供。检索侧含多步管线：原子声明拆解、混合检索、语义重排（付费层，无密钥时回退为纯关键词）、域名权威评分、矛盾检测、引用存活探测与 Ed25519 签名证据记录。独立开发者的非商业业余项目，扫描版 PDF 不支持。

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

- verify 接口返回逐声明判定与引文，输出 allow/correct/escalate/block 决策
- 对自有文档的校验不做模型调用与搜索调用，按规则精确比对金额、日期、标识符等
- 每条声明经多步验证管线（原子拆解、矛盾检测、跨源共识、置信度校准）
- 同一 verify 调用通过 REST /verify、Python SDK 与 MCP 工具返回相同结果

## 适用场景

- 在 agent 执行付款、回复客户、提交文件前核验声明真伪
- 为 deep-research agent 检查所引 URL 是否存活或疑似编造
- 对研究结论做事实核查并获取带引用与置信度的答案

## 场景标签

 · 领域:LLM 基础设施/agent 工具

## 证据(README 行号)

> L9: **Verify every claim before your agent acts.** LastSearch checks what an agent is about to act on (a payment, a repl
> L15: It is also research infrastructure: real-time web search, evidence extraction and cited answers with an estimated c
> L39: The same call is available as `POST /verify`, as `client.verify(...)` in the Python SDK and as the `verify` MCP too

## 星数曲线

```mermaid
xychart-beta
    title "LastSearch-HQ/lastsearch 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `87ae48a604f0` · [字段定义](../../DATASET.md)*
