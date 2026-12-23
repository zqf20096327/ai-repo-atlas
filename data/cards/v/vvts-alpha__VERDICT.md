# vvts-alpha/VERDICT

⭐ 41 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/vvts-alpha/VERDICT) · 组织维护

**面向授权测试者的桌面 AI 渗透测试工具，产出带证据的发现**

VERDICT 是一个 Windows 桌面应用，将模型引导的调查与确定性探针结合，对 Web/API 应用做登录后安全评估：映射站点结构、跨账户角色测试、复核每个发现对应的请求/响应与浏览器证据，并导出 HTML/PDF/Markdown/CSV 报告。覆盖注入、访问控制、会话、业务逻辑、密钥暴露与盲回调检测。应用内嵌运行时与服务，本地运行评估；需自备 LLM 凭据，可选接入 Burp Suite Pro 做主动扫描。许可为 PolyForm Noncommercial，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 URL 出发的评估工作流：站点映射、角色定义、发现复核、报告导出
- 内嵌浏览器支持 SSO/MFA/CAPTCHA 手动登录并捕获会话后继续诊断
- 基于重放的发现确认：需阴性对照失败加至少两次阳性重放
- 可选 Burp Suite Professional 主动扫描与 Collaborator 带外回调

## 适用场景

- 对自己拥有或获授权的系统做自动化 Web 安全评估
- 需要登录态（SSO/MFA）的应用渗透测试取证
- 生成含请求/响应证据的评估报告用于复核

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Web and API security assessments, from login to evidence, in one desktop app.**
> L15: VERDICT combines model-guided investigation with deterministic probes and evidence review. The Windows app includes
> L31: |**Review evidence**|Inspect findings alongside requests, responses, and captured browser evidence. Tested, exclude

## 星数曲线

```mermaid
xychart-beta
    title "vvts-alpha/VERDICT 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 31 --> 42
    line [32, 33, 34, 33, 32, 33, 34, 35, 38, 39, 40, 41, 41]
```

2026-11-24 32 → 2026-12-23 41（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `058258372ddb` · [字段定义](../../DATASET.md)*
