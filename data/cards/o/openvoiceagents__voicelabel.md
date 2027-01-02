# openvoiceagents/voicelabel

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/openvoiceagents/voicelabel) · 组织维护

**给团队一键白标部署开源语音 AI 平台**

Voicelabel 是一个自托管部署工具：一条命令把 Dograh 或 LiveKit 等开源语音 AI 平台重新品牌化（替换名称、Logo、配色、favicon、邮件与 Web widget），移除上游遥测与托管服务调用，关闭公开注册并提供团队管理。安装器支持 Ubuntu 服务器或 AWS/Azure/Google Cloud，装完给出私有设置页录入品牌与管理员账号；每周跟随上游新版本重新打标，重复运行安装命令即可升级，数据与品牌保留。Apache-2.0，自身不托管、不收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令白标 Dograh 或 LiveKit，附私有品牌设置页
- 支持 AWS/Azure/Google Cloud 一行部署与 Ubuntu 22.04/24.04 自有服务器
- 每周对上游新版本重新打标，重跑安装命令即升级且数据保留
- 电话接入支持 Twilio/Telnyx/Plivo/Exotel/Cloudonix/PBX 与 SIP trunk

## 适用场景

- 把开源语音 AI 平台打包成自有品牌产品交付客户
- 在企业自己的服务器上部署内部语音 agent 平台并管理团队成员
- 替代按分钟计费的托管语音 AI 服务，自管服务器与数据

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L1: # Voicelabel: white-label open-source voice AI platforms
> L23: Voicelabel does that work for you, and keeps doing it on every upstream release. Run one command, fill in one setup
> L140: |Dograh|Visual voice agent builder, calls, recordings, web widget|Working|

## 星数曲线

```mermaid
xychart-beta
    title "openvoiceagents/voicelabel 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b9cef3feceaa` · [字段定义](../../DATASET.md)*
