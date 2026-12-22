# kunalgoesbyken/pith

⭐ 33 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/kunalgoesbyken/pith) · [官网](https://pithtype.com) · 个人维护

**给 Windows/Linux 全系统文本框提供本地离线自动补全的工具**

Pith 在系统任意文本框中基于本地小模型生成灰色续写建议，Tab 采纳短语，Ctrl+Right 采纳单词，Esc 隐藏；另支持 Ctrl+Shift+Space 主动请求建议、拼写错误修正与 Windows 离线语音听写。模型在 CPU 上运行，8 GB 内存即可，最小模型约占 340 MB 内存，输入内容不离开本机、无账户无遥测。Windows 提供安装包/Scoop/便携版，Linux（X11）提供脚本、deb、AppImage 与 AUR 构建。支持 Gmail in Chrome、Notepad、Discord、Teams、Slack 等文本框；不支持 Google Docs，永不读取密码字段。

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

- 本地 CPU 推理的灰色 ghost-text 续写，Tab/Esc 交互
- 四个可选模型（Granite 4.0 350M、Qwen3 0.6B/1.7B、Qwen3.5 2B），按内存自动选择
- 离线语音听写（Whisper tiny.en，44 MB，仅 Windows）
- 隐私设计：无键盘钩子、不读密码字段、无遥测

## 适用场景

- 在邮件、聊天、记事本等任意输入框获得补全建议
- 内网或离线环境下写作而不上传文本
- 低配笔记本上用小模型做输入加速

## 场景标签

`AI 写作` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L6:  Local autocomplete for every text box. Free, open source, and nothing you type leaves your PC.
> L22:  A small model runs on your CPU. What you type is never sent anywhere. No account and no telemetry.
> L114: |In Settings|`model` in `config.toml`|Made by|Download|Memory|Speed|Accuracy|License|

## 星数曲线

```mermaid
xychart-beta
    title "kunalgoesbyken/pith 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22"]
    y-axis "stars" 16 --> 34
    line [17, 22, 24, 27, 30, 32, 33, 33]
```

2026-12-10 17 → 2026-12-22 33（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2e341c439fb5` · [字段定义](../../DATASET.md)*
