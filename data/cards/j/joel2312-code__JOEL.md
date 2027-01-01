# joel2312-code/JOEL

⭐ 15 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/joel2312-code/JOEL) · 个人维护

**带钢铁侠风格 HUD 的个人电脑语音助手**

JOEL 是运行在个人电脑上的语音助手：通过唤醒词、点击或输入指令，实现桌面控制（应用、文件、窗口、音量）、邮件与日历读取、屏幕视觉问答、文档问答、网页浏览、长期记忆与语音身份识别。AI 大脑通过 BRAIN 配置项切换，支持 10+ 提供商及本地模型，带 key 自动轮换；风险操作默认弹出拒绝式确认对话框，个人数据保留在本地。提供 Windows/macOS/Linux 安装脚本，需 Python 3.10-3.14、麦克风与至少一个 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10+ AI 提供商可切换，支持本地离线模型，断网自动回退本地后端
- Wake word、语音活动检测与 Voice ID 三段式语音链路
- 风险操作的 Allow/Don't Allow 确认机制，默认拒绝
- 长期记忆按语义召回，可在 HUD 中查看、编辑、删除

## 适用场景

- 用语音打开应用、管理文件和控制窗口
- 让 AI 读取屏幕内容并解释报错
- 查询 Word/PPT/PDF 文档并编辑 Excel 与 Word
- 管理提醒、日程简报与每日例行任务

## 场景标签

`AI 助手` `语音 Agent` `文档问答` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### A personal voice assistant for your computer — with a glowing Iron-Man-style HUD
> L27: |🧠 **Any AI brain**|10+ providers plus local models, with automatic key rotation when one hits its limit.|
> L95: Set `BRAIN` in `config.py` (or run `scripts/set_api_key.bat` / `python app/set_api_key.py`). Each provider's key li

## 星数曲线

```mermaid
xychart-beta
    title "joel2312-code/JOEL 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-27", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-16 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `b1b44135c279` · [字段定义](../../DATASET.md)*
