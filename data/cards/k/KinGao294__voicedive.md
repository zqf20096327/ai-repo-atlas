# KinGao294/voicedive

⭐ 247 · Swift · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/KinGao294/voicedive) · 个人维护 · 中文 README

**语音操控 Mac 与 AI Agent 的开源 macOS 应用**

macOS 上的语音驱动桌面自动化工具，纯 Swift 零第三方依赖：按 Q+Space 触发后，通过本机语音识别将口头指令转为打开应用、滚动网页、发消息、调度 AI Agent 等操作。采用本地口令/红包/AI 转告零成本通道 + OpenRouter 快脑/慢脑模型的三层分流，内置本地 Markdown 记忆纠错、语音回复、蓝色光圈操作可视化与硬编码安全闸门。支持下载安装包、终端脚本与源码编译三种安装方式，要求 Apple 芯片与 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本机语音识别 + 快脑/慢脑双模型路由，本地口令零模型费执行
- 内置 26 款 AI Agent 零模型直连转告（原话递入输入框并回车）
- 本地 Markdown 记忆文档支持口头教词、拼音同音纠错、永久生效
- 硬编码安全闸门：密码区禁区、高危动作需亲口放行、防提示词注入

## 适用场景

- 双手离开键鼠用语音操控 Mac 上的办公软件和浏览器
- 口头把任务转告给 Codex、Claude Code 等 AI Agent 代写代码
- 给微信发消息和定位抢红包（需自行评估风控风险）
- 教一次专有名词纠正语音识别的听错

## 场景标签

`GUI 自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L59: 按一次 Q + Space （按住 Q 点一下空格），之后双手离开键鼠。无论是日常办公软件、浏览器、系统开关，还是让 AI 去使唤另一个 AI，开口就办：
> L62: - **AI 使唤 AI（内置 26 款 AI Agent 零成本转告）**：直接跨软件调度 **Grok Bot、Grok Build、Codex、Claude、Claude Code、Cursor、ChatGPT、Gemini
> L107: VoiceDive 采用「**本地零成本通道 + 快脑决策模型 + 慢脑多模态模型**」三层分流，只把真正需要思考的话发给 OpenRouter：

## 星数曲线

```mermaid
xychart-beta
    title "KinGao294/voicedive 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 246 --> 248
    line [247, 247]
```

2027-01-01 247 → 2027-01-02 247（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b9a0a14e1376` · [字段定义](../../DATASET.md)*
