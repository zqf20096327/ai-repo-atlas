# kunalgoesbyken/pith

⭐ 32 · Rust · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/kunalgoesbyken/pith) · [官网](https://pithtype.com) · 个人维护

**Windows/Linux 全文本框本地离线自动补全工具，输入不出本机**

系统级输入补全工具：在任意文本框中，用户停顿时在光标处显示灰色的句子续写，Tab 保留下一短语，Esc 隐藏，另支持拼写修正、Ctrl+Shift+Space 主动请求建议以及可选的本地语音听写。小型语言模型在 CPU 上运行（约 340 MB 起内存），无账号、无遥测，输入内容不外发。提供 Windows 安装包与 Scoop，Linux 提供 deb/AppImage/脚本安装，Linux 支持标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意文本框的灰色 ghost-text 补全，Tab/Ctrl+Right/Esc 快捷键交互
- 本地 CPU 运行小型模型，支持 Granite 4.0 350M 与 Qwen3 系列，按内存自动选择
- 听写功能本地运行 44 MB Whisper tiny.en 语音模型
- 密码框与登录界面永不读取，无遥测

## 适用场景

- 邮件与聊天软件里快速补全句子
- 离线环境下不打字上云的文本建议
- 低配笔记本上轻量使用 LLM 补全

## 场景标签

`AI 写作` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L6:  Local autocomplete for every text box. Free, open source, and nothing you type leaves your PC.
> L22:  A small model runs on your CPU. What you type is never sent anywhere. No account and no telemetry.
> L34: - **Tab** keeps the next phrase, up to a comma or full stop, and the rest stays in grey for the next Tab. **Ctrl+Ri

## 星数曲线

```mermaid
xychart-beta
    title "kunalgoesbyken/pith 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 16 --> 33
    line [17, 22, 24, 27, 30, 32, 32]
```

2026-12-10 17 → 2026-12-19 32（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `446fb292c4ae` · [字段定义](../../DATASET.md)*
