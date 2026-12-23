# kunalgoesbyken/pith

⭐ 33 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/kunalgoesbyken/pith) · [官网](https://pithtype.com) · 个人维护

**Windows/Linux 全文本框本地离线自动补全工具**

系统级输入补全工具：用户在任意文本框停顿时，本地 CPU 运行的小模型在光标后以灰色文字给出句子的剩余部分，Tab 保留下一短语，Esc 隐藏。支持拼写纠正建议、Ctrl+Shift+Space 主动请求补全、Windows 离线听写（Whisper tiny.en 语音模型）。数据全部留在本机，无账号、无遥测，仅在下载模型与检查更新时联网。Windows 提供安装包/Scoop/便携版，Linux 为实验性支持（deb/AppImage/AUR/安装脚本），依赖 AVX2 CPU。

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

- 本地小模型在 CPU 上运行，输入内容不离开本机
- 4 个可选 base 模型（Granite 4.0 350M、Qwen3 0.6B/1.7B、Qwen3.5 2B），按内存与核心数自动挑选
- 最小模型约 430 MB 内存、单个 15 MB 可执行文件
- 密码框、密码管理器与登录界面永不读取

## 适用场景

- 在 Gmail/Notepad/Slack 等文本框中获得灰色幽灵文字补全
- 离线环境下打字加速与拼写纠正
- 隐私敏感用户不希望输入内容上传云端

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f80005867453` · [字段定义](../../DATASET.md)*
