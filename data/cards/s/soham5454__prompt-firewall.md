# soham5454/prompt-firewall

⭐ 4 · Python · 推送 2026-12-21 · [GitHub](https://github.com/soham5454/prompt-firewall) · 个人维护

**本地三层防火墙：检测提示注入与越狱攻击**

本地运行的 FastAPI 服务，在提示词到达 LLM 前依次执行三层检查：正则规则、TF-IDF + LogisticRegression 分类器、本地 Ollama LLM judge（对疑难样本升级判定）。含 Base64/ROT13/leetspeak 等去混淆处理与多语言路由模式，judge 出错或超时时 fail-closed 拦截。返回 verdict/score/reason/layer 四字段。README 声明其为研究原型，非生产安全产品；盲集召回率 0.44-0.76，依赖本地训练分类器后才能运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三层管线：正则规则 → TF-IDF 分类器 → 本地 LLM judge 逐层升级
- 去混淆层解码 Base64/ROT13/URL/HTML/leetspeak/隐藏字符
- fail-closed：judge 错误或超时时直接拦截
- 多语言路由模式（lang_aware）覆盖非拉丁文本

## 适用场景

- 在自建 LLM 应用前置一道本地提示注入检查端点
- 研究提示注入检测管线的分层路由与阈值设计
- 本地复现/评估其数据集划分与评测报告流程

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: **Check every prompt before it reaches your LLM.** A local, three-layer firewall against prompt injection and jailbr
> L16: - **Three layers:** regex rules, then a TF-IDF classifier, then a local LLM judge for harder cases.
> L20: - **Ready to use:** FastAPI endpoint, dashboard and a protected chatbot. No cloud API key needed.

## 星数曲线

```mermaid
xychart-beta
    title "soham5454/prompt-firewall 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `04b9e02f433f` · [字段定义](../../DATASET.md)*
