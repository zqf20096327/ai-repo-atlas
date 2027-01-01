# CerkezEkremm/Mira

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/CerkezEkremm/Mira) · 个人维护

**面向 Windows 11 的土耳其语本地语音桌面助手（原型）**

本地运行的土耳其语语音桌面助手原型：以 "Hey Mira"、双击掌声或快捷键唤醒，将语音转为文本后执行应用控制、音量/亮度/电源、YouTube Music、定时提醒、文件操作、系统维护等任务，再读回 Windows 状态验证结果并语音答复。语音识别、聊天模型（经 Ollama 运行 qwen3 4b）与语音合成都可在本机执行，无需付费 API 或账号。由单个开发者在单台机器上开发测试，仅支持 Windows 11，不支持 macOS/Linux，默认仅理解与使用土耳其语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音识别、聊天模型与语音合成全部本地运行，无需付费 API 或账户
- "Hey Mira"、双击掌声或 Ctrl+Alt+J 唤醒，执行后读回屏幕结果验证
- 覆盖应用控制、音量/亮度/电源、YouTube Music、文件、系统维护与自动化例行任务
- 关闭/删除等风险操作前要求确认，数据留存于本地 data/ 目录

## 适用场景

- 用土耳其语语音控制 Windows 应用、音量、亮度与电源
- 语音播放和查询 YouTube Music 歌曲
- 语音查询天气、汇率或总结本地文档
- 配置例行自动化任务（文件夹监控、备份）

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **Windows için Türkçe sesli masaüstü asistanı.** "Hey Mira" ya da çift alkışla uyanır, komutu anlar, işi yapar, sonu
> L33: - Ollama (sohbet için; `--no-llm` ile onsuz da çalışır)

## 星数曲线

```mermaid
xychart-beta
    title "CerkezEkremm/Mira 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d44474a47f87` · [字段定义](../../DATASET.md)*
