# firice/relay-translate

⭐ 38 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/firice/relay-translate) · 个人维护 · 中文 README

**免费翻译聚合接口，兼容 OpenAI/DeepL 协议供客户端直连**

以 Node.js/Docker 部署的翻译接口聚合服务，将多家公开免费翻译通道聚合为一个端点，同时暴露 OpenAI 协议与 DeepLX/DeepL 协议，几路引擎自动切换。支持纯文本、HTML 标签、长段落处理，提供多渠道结果对比页面与模型列表查询接口。不记录原文与访问者 IP；无 SLA，声明仅供个人学习自用，本体质是协议转换层，译文由第三方服务提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时提供 OpenAI 协议与 DeepLX/DeepL 协议端点
- 多路引擎自动切换，某引擎失败自动换下一个
- 提供多渠道结果对比页面与 GET /v1/models 模型查询
- 支持 ACCESS_TOKEN 令牌与默认目标语言等配置项

## 适用场景

- 给陪读蛙、沉浸式翻译等浏览器翻译工具填一个免 Key 翻译地址
- 为 NextChat/LobeChat 提供 OpenAI 兼容的翻译端点
- 本地部署一个不记录原文与 IP 的自用翻译接口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: 不用申请 Key 的翻译接口。几路引擎自动切换，同时支持 **OpenAI 协议** 和 **DeepLX / DeepL 协议**，陪读蛙、沉浸式翻译、Pot 填上地址就能用。
> L88: 本项目只做协议转换，译文由第三方服务提供，作者不对内容准确性负责。如相关权利方有异议，删除对应渠道即可。

## 星数曲线

```mermaid
xychart-beta
    title "firice/relay-translate 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 14 --> 40
    line [16, 26, 25, 27, 31, 35, 38, 38]
```

2026-12-03 16 → 2026-12-21 38（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6a4481095928` · [字段定义](../../DATASET.md)*
