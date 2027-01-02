# aizuda/apipig

⭐ 27 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/aizuda/apipig) · [官网](https://apipig.aizuda.com/) · 组织维护 · 中文 README

**企业内部 AI 网关与控制台：统一多模型接入、密钥托管与调用审计**

以 Go 实现的 AI 网关，把多模型接入、账号池、API Key 托管、路由策略、权限控制与调用审计收进同一平台，业务系统只对接一个入口。对外提供 OpenAI 与 Anthropic 双兼容协议（聊天、嵌入、图片生成、重排、语音合成、语音识别等端点），支持渠道适配、失败回退、限流熔断，并内置 Git WebHook AI 代码评审与微美元计费账本。存储支持 SQLite、MySQL、PostgreSQL，提供 Docker Compose 部署与 GoReleaser 打包。AGPL-3.0 开源，附加禁止山寨换皮商用条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双协议端点，含聊天/嵌入/图片生成/重排/语音合成/语音识别
- 账号池与密钥托管，AES-256-GCM 加密存储，Token 仅哈希入库
- 路由策略、限流熔断、失败回退与调用日志审计，RPM/TPM 本地内存计数
- GitHub/GitLab/Gitee WebHook 触发的 AI 代码评审

## 适用场景

- 企业内部统一 LLM 接入口，收敛散落在各服务的 API Key
- 多上游渠道切换与失败回退的网关部署
- 对模型调用做权限、限流与用量计费审计
- 对代码仓库的 Push/PR 自动触发 AI 评审

## 场景标签

`模型网关` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: free ai gateway 免费 ai 网关，企业级内部 AI 中转服务（ai中转站）。
> L7: > APIPIG 把多模型接入、账号池、API Key 托管、路由策略、权限控制和调用审计收进同一套 AI 网关与控制台。业务系统只对接一个入口，上游模型切换、渠道调整和安全治理都在平台侧完成。
> L152: |**Anthropic**|`POST /v1/messages`|Claude 消息（Claude Code 直接接入，流式事件转换）|

## 星数曲线

```mermaid
xychart-beta
    title "aizuda/apipig 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-18", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-12-04 23 → 2027-01-02 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ef126588ff29` · [字段定义](../../DATASET.md)*
