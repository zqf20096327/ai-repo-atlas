# CoolThingsInc/intersection

⭐ 5 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/CoolThingsInc/intersection) · [官网](https://coolthingsinc.github.io/intersection) · 个人维护

**自托管 LLM 网关：密钥、限额、用量与 SSO**

以单容器部署的自托管 LLM 网关：为人员与程序签发密钥，按美元或代币在小时/天/周/月粒度对密钥、个人或项目设限额，记录谁调用了哪个模型及其成本。请求格式与模型不匹配时做翻译，使 Claude Code 可搭配 GPT、Codex 搭配 Claude；内置 Google/Entra/Okta/OIDC 登录、角色、SCIM、审计日志与 OpenTelemetry。服务器为单一 23 MB 程序，数据存于单个 SQLite 文件。作者声明其编写的语言与产品均未经外部审计，建议谨慎用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按美元或代币对密钥/个人/项目设时限限额，超限即拒绝新请求
- 请求与模型格式不符时自动翻译，并说明被省略的内容
- OIDC/Google/Entra/Okta 登录、SCIM、角色、审计日志、OpenTelemetry 均含在内，无付费版
- 单二进制 23 MB、单 SQLite 文件存储，Docker 镜像 15 MB

## 适用场景

- 给团队统一签发 LLM API 密钥并控制预算与用量
- 让 Claude Code、Codex 等编程工具经同一网关调用不同模型
- 追溯各项目调用模型的花费与请求记录

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: Intersection, a self-hosted LLM gateway: keys, limits, usage, SSO
> L13: People, bots and products reach every model through one address, with keys that you issue. You see who called what,

## 星数曲线

```mermaid
xychart-beta
    title "CoolThingsInc/intersection 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-31 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `32d20595060d` · [字段定义](../../DATASET.md)*
