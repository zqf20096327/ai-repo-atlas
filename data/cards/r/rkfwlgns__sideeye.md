# rkfwlgns/sideeye

⭐ 3 · Swift · MIT · 推送 2026-12-12 · [GitHub](https://github.com/rkfwlgns/sideeye) · [官网](https://alexjkal.com) · 个人维护

**macOS 邮件客户端：本地钓鱼检测加可选 AI 扫描**

面向 macOS 的开源邮件应用，通过 IMAP 读取 Gmail、Yahoo、Outlook 个人账户，对每封邮件给出三级可疑度判定并附明文理由。核心是本地运行的快速规则检查（发件人伪造、相似域名、链接跳转、附件伪装、诈骗名单），可选开启 AI 深度扫描：用 Ollama 本地运行，或自带 Anthropic/OpenAI key。密码存于 Keychain，无服务器无追踪；仅处理最近 365 封、7 天内邮件才做深度扫描；暂不支持发送邮件与企业版 Microsoft 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地快速检查生成 sus score，证据带明文理由（伪装域名、伪装附件等）
- AI 判定只能提高警惕级别，不能把邮件标记为更安全
- 支持 Ollama 本地运行 AI 或自带 Anthropic/OpenAI key
- 无服务器、无追踪，密码存于 macOS Keychain

## 适用场景

- 日常收件时识别钓鱼邮件与诈骗链接
- 在本地运行 AI 检查邮件，数据不出本机
- 用演示收件箱了解各类可疑邮件的特征

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  The Mac email app that gives sketchy messages the side-eye they deserve.
> L57: Then, if you turn it on, **AI** reads each email for scams the checks can't see, like a perfectly polite "Hi, it's 
> L59: Use **Ollama** to run the AI free on your own Mac, where nothing leaves your computer, or bring your own **Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "rkfwlgns/sideeye 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `057de201ebf1` · [字段定义](../../DATASET.md)*
