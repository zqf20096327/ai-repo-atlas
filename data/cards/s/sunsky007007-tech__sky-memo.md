# sunsky007007-tech/sky-memo

⭐ 274 · C · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sunsky007007-tech/sky-memo) · 个人维护 · 中文 README

**ESP32-S3 墨水屏口袋语音便签：录音转写并自动归档为日程/待办/笔记**

基于 Waveshare ESP32-S3 ePaper-1.54 硬件的语音便签设备固件：按住 BOOT 键录音，音频上传至阿里云百炼做语音识别（qwen3-asr-flash），再由 LLM（qwen3.7-plus）按 JSON schema 分类为日历、待办或普通笔记并落盘 SD 卡；支持断网时 pending 队列离线暂存、固定手势与按住说话的 Ask 问答（基于卡内笔记内容回答并 TTS 朗读）、本地 Web 管理页、API key 运行时替换。固件用 PlatformIO 构建，密钥编译进固件，需自备 DashScope key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录音→ASR→LLM 分类→SD 卡归档（calendar/todo/note 三类）
- 离线队列：断网录音暂存 pending，30 秒重试，三次失败标记 failed 但不删音频
- Ask 问答基于设备端笔记目录与转写内容，TTS 缓存后本地播放
- 长音频分片转写以规避 HTTP 读超时，Base64 流式上传节省 SRAM

## 适用场景

- 随手口述备忘，设备自动转成日程或待办
- 离线采集笔记，恢复联网后自动上传归档
- 向设备语音提问今天/未来 7 天有什么安排

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: Hold BOOT, speak, release. The audio goes to Alibaba Bailian, comes back as a
> L12:                  +-> qwen3-asr-flash   ->  .txt        transcript
> L177: cp include/secrets.h.example include/secrets.h   # fill SKY_API_KEY, etc.

## 星数曲线

```mermaid
xychart-beta
    title "sunsky007007-tech/sky-memo 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 85 --> 322
    line [104, 149, 179, 207, 224, 248, 252, 258, 271, 281, 288, 296, 302, 303, 274, 274]
```

2026-12-04 104 → 2026-12-26 274（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bc74073d7794` · [字段定义](../../DATASET.md)*
