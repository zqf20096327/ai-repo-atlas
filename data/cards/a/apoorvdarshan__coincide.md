# apoorvdarshan/coincide

⭐ 7 · HTML · MIT · 推送 2027-01-01 · [GitHub](https://github.com/apoorvdarshan/coincide) · [官网](https://coincide.dev) · 个人维护

**macOS 上的开源 AI 垃圾邮件过滤器：本地模型判定 Apple Mail 邮件**

以 Apple Mail 扩展形式运行：每封新邮件交给语言模型判定是否为垃圾/钓鱼邮件，Coincide 据此移动到 Junk 文件夹。用户可选模型：Apple Intelligence（本地、免费）、Ollama/LM Studio 等本地服务、自有 API key 接入 OpenAI/Anthropic/Google Gemini 等 OpenAI 兼容服务，或 Claude Code/Codex/OpenCode 命令行工具。模型只输出分类结果与一句理由，无工具权限，邮件文本按数据处理。提供黑白名单规则、备用模型回退、Activity 页面记录。无服务器、无账号、无统计。仅支持 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Apple Intelligence、本地模型（Ollama/LM Studio）、自有 API key、CLI 工具四种模型接入方式
- 代码预检事实（域名不匹配、发件人校验失败、伪造 Re: 等）与模型判定结合
- 邮件文本视为数据而非指令，模型无工具权限
- 无服务器与账号，本地模型路径下邮件不出 Mac

## 适用场景

- 用本地模型过滤 Apple Mail 里的垃圾与钓鱼邮件
- 不想把邮件上传到第三方托管过滤服务
- 为 Mail 中所有账号（含 IMAP）统一做垃圾邮件拦截

## 场景标签

 · 领域:效率工具/邮件安全

## 证据(README 行号)

> L9: An open-source spam filter for Apple Mail on macOS. A Mail extension hands each new message to a language model, whi
> L11: You choose the model:
> L25: 4. Coincide adds facts it checked in code: a well-known name on an unrelated domain, failed sender checks, links th

## 星数曲线

```mermaid
xychart-beta
    title "apoorvdarshan/coincide 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17", "2026-12-27", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-10 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6a1277e96dab` · [字段定义](../../DATASET.md)*
