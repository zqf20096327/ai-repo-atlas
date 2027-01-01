# cihataykas/OpenGrammar

⭐ 12 · Swift · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/cihataykas/OpenGrammar) · [官网](https://opengrammar.cihataykas.com) · 个人维护

**macOS 本地写作助手：任意应用内纠错、翻译与改语气**

运行在 Mac 上的系统级写作助手：选中文字后按快捷键即可纠错、翻译、解释或切换语气，结果可直接写回原位；支持输入时实时下划线标错、按词查询句中释义、个人词典保护专名，并可读取屏幕上图片/视频中的文字。模型以 MLX 在设备本地运行（Gemma 4 E4B 4-bit），文本不离开本机。需 Apple Silicon、macOS 26+、约 16 GB 内存与 5.2 GB 模型磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 Mac 应用内快捷键触发纠错/翻译/解释/语气切换，结果写回原处
- 模型经 MLX 在设备本地运行，文本不上传
- 输入时实时下划线标错，可按应用关闭
- 按应用自适应起始语气并记忆偏好

## 适用场景

- 写英文邮件时快速纠正语法并调整为正式语气
- 在聊天应用里把外语消息即时翻译成中文再回复
- 阅读图片或锁定文档中的文字并获得解释

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Correct, translate and understand text in any Mac app, with a language model that runs on your Mac. Nothing you writ
> L60: |`Sources/OpenGrammarEngine`|Runs the model with MLX and keeps evaluated prompts, so answers start after about 0.15
> L24: - A Mac with Apple silicon. The model takes about 4.5 GB of memory while the app runs, so 16 GB or more is recommen

## 星数曲线

```mermaid
xychart-beta
    title "cihataykas/OpenGrammar 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 13
    line [4, 9, 10, 12, 12]
```

2026-12-27 4 → 2027-01-01 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a1be4c5cdb1d` · [字段定义](../../DATASET.md)*
