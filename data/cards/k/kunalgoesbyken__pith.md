# kunalgoesbyken/pith

⭐ 36 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/kunalgoesbyken/pith) · [官网](https://pithtype.com) · 个人维护

**本地运行的全系统文本框自动补全：灰色续写，Tab 采纳**

面向 Windows 与 Linux 终端用户的输入补全工具：在任意支持的文本框中，暂停打字时于光标后以灰色显示句子续写，Tab 保留下一短语，Esc 隐藏；另提供拼写修正、快捷短语展开与 Windows 离线听写。小型 LLM 在 CPU 上本地推理，无账号、无遥测，密码框永不读取。Windows 提供安装包/Scoop，Linux 提供安装脚本/deb/AppImage，亦可从源码构建（Rust+CMake）。Linux 支持为实验性。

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

- CPU 本地推理，8 GB 内存即可，最小模型约占用 430 MB，单个 15 MB exe
- 四种可选本地模型（Granite 4.0 350M / Qwen3 0.6B / Qwen3 1.7B / Qwen3.5 2B，Apache 2.0）
- Tab/Ctrl+Right/Esc 的灰色文本补全交互，支持拼写修正与快捷回复
- Windows 离线听写（Whisper tiny.en，44 MB，本地运行）

## 适用场景

- 在 Gmail、Notepad、Slack 等应用中获得全系统离线补全
- 离线环境或注重隐私的场景下替代云输入辅助
- 用快捷键根据上文生成简短回复或展开速记

## 场景标签

`AI 写作` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L6:  Local autocomplete for every text box. Free, open source, and nothing you type leaves your PC.
> L22:  A small model runs on your CPU. What you type is never sent anywhere. No account and no telemetry.
> L118: |Granite 4.0 350M|`granite4-350m`|IBM|237 MB|~430 MB|Very fast|Fewer mistakes|Apache 2.0|

## 星数曲线

```mermaid
xychart-beta
    title "kunalgoesbyken/pith 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 39
    line [17, 22, 24, 27, 30, 32, 33, 34, 35, 37, 36, 36]
```

2026-12-10 17 → 2027-01-02 36（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2bbcfd95894f` · [字段定义](../../DATASET.md)*
