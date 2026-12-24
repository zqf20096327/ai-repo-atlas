# sundew-sh/sundew

⭐ 10 · Python · Apache-2.0 · 推送 2026-10-11 · [GitHub](https://github.com/sundew-sh/sundew) · [官网](https://sundew.sh) · 组织维护

**针对自主 AI 代理的蜜罐：生成独特人设诱捕并指纹识别**

部署看起来真实的仿真服务（MCP 服务器、REST API、AI 发现面），吸引自主 AI 代理访问，并通过时序一致性、路径枚举、头部异常、提示泄漏、MCP 行为五类信号进行行为指纹识别，将访问者分类为 human/automated/ai_assisted/ai_agent。核心机制是 persona 引擎：每次部署由 LLM（本地 Ollama 或云 API）生成独特一致的身份，运行期响应预生成缓存、无 LLM 延迟；无 LLM 时可使用预置人设包。提供 Docker、pip 与源码三种运行方式，并可作为 MCP 服务器供 Claude 查询蜜罐数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- persona 引擎为每个实例生成独特的公司名、API 结构、响应格式与人设
- 五类行为信号加权打分，四级分类（human/automated/ai_assisted/ai_agent）
- 陷阱面覆盖 MCP 服务器、带 Swagger 的 REST API 与 AI 发现文件
- 可作 MCP 服务器，从 Claude 查询捕获的会话数据

## 适用场景

- 检测环境中访问内部服务的自主 AI 代理
- 收集 AI 代理攻击行为数据用于安全研究
- 部署多样化蜜罐避免代理识别绕过

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: Sundew deploys realistic-looking services that attract autonomous AI agents, then fingerprints and classifies their
> L25: Sundew fills that gap. It exposes the surfaces AI agents actually interact with -- MCP servers, OpenAPI specs, AI p
> L101: The persona is generated using an LLM (local via Ollama or cloud API) at deploy time. Responses are pre-generated,

## 星数曲线

```mermaid
xychart-beta
    title "sundew-sh/sundew 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e6afdc92c69f` · [字段定义](../../DATASET.md)*
