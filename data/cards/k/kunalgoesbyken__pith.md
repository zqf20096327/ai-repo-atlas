# kunalgoesbyken/pith

⭐ 33 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/kunalgoesbyken/pith) · [官网](https://pithtype.com) · 个人维护

**Windows/Linux 全局本地自动补全：CPU 上小模型续写，数据不出机**

面向 Windows 和 Linux 终端用户的系统级输入补全工具：在任何支持的文本框中暂停打字后，CPU 上运行的小语言模型以灰字显示句子的剩余部分，Tab 保留短语，Ctrl+Right 保留单词，Esc 隐藏；另提供拼错词修正、即时触发、快捷回复生成与 Windows 离线语音听写（Whisper tiny.en）。默认纯 CPU 运行，需 AVX2，无账户无遥测。支持按 RAM 自动选择 Granite/Qwen 模型。Linux 支持为实验性，Wayland 路径尚未在真实桌面会话验证；不读取密码框。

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

- 系统级 ghost-text 补全：覆盖 Chrome/Edge、Notepad、Slack、Teams 等文本框
- 纯本地 CPU 推理，最小模型约 340 MB 内存，单个 14 MB exe
- 内置 4 个 Apache 2.0 模型（Granite 4.0 350M / Qwen3 系列）按内存自动选择
- Windows 离线语音听写使用 Whisper tiny.en 8-bit（44 MB）

## 适用场景

- 写作邮件或聊天时用 Tab 接受灰字续写减少打字
- 无网络或注重隐私环境下离线完成句子补全
- 在任意输入框获得拼错词修正建议

## 场景标签

`AI 写作` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L6:  Local autocomplete for every text box. Free, open source, and nothing you type leaves your PC.
> L22:  A small model runs on your CPU. What you type is never sent anywhere. No account and no telemetry.
> L32: Pause while you type and Pith shows the rest of your sentence in grey at the caret.

## 星数曲线

```mermaid
xychart-beta
    title "kunalgoesbyken/pith 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-23"]
    y-axis "stars" 16 --> 34
    line [17, 22, 24, 27, 30, 32, 33, 33]
```

2026-12-10 17 → 2026-12-23 33（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `eb5b00740490` · [字段定义](../../DATASET.md)*
