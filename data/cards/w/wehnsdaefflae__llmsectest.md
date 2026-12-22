# wehnsdaefflae/llmsectest

⭐ 10 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/wehnsdaefflae/llmsectest) · [官网](https://llmsec.dev) · 个人维护

**对运行中的 LLM 应用做黑盒安全测试的 pytest 插件**

以 pytest 插件形式运行的 LLM 应用安全测试工具：通过应用的 endpoint 反复发送提示注入、敏感信息泄露、过度代理、资源耗尽、RAG 投毒等探针，覆盖 OWASP LLM Top 10 (2026) 全部十个类别，并报告哪些攻击被挡住、哪些造成泄露。输出 SARIF v2.1.0、HTML、JSON、Markdown 报告并附 CVSS v4.0 基础分，可接入 GitHub code scanning 与 CI。另有依赖清单扫描、序列化模型文件扫描（不反序列化）与向量存储离线检查等白盒模式。声明为 pre-alpha 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖 OWASP LLM Top 10 (2026) 全部十类，含 JailbreakBench/AdvBench 红队语料
- 输出 SARIF v2.1.0/HTML/JSON/Markdown 报告，带 CVSS v4.0 分与 partialFingerprints
- 区分攻击被抵御与扫描未送达，不可达目标报告 INCOMPLETE 而非 PASSED
- 泄漏 oracle 先去混淆，可捕获 base64/hex/ROT13/全角/零宽编码的泄露

## 适用场景

- 在 CI 中对聊天类 LLM 应用做提示注入与泄露测试
- 扫描依赖清单与序列化模型文件找供应链风险
- 检测多租户 RAG 的向量存储隔离与间接注入问题
- 上传 SARIF 到 GitHub code scanning 跟踪告警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: this tool does. It talks to your application over its own endpoint, a few hundred times, the
> L16: it is a pytest plugin, and it writes SARIF, so it goes where your tests already go.
> L152: Every provider is wrapped in one `LLMAdapter` contract, so a probe targets any model the same way.

## 星数曲线

```mermaid
xychart-beta
    title "wehnsdaefflae/llmsectest 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb3614463c4e` · [字段定义](../../DATASET.md)*
