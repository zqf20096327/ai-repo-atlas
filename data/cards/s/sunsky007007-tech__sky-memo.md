# sunsky007007-tech/sky-memo

⭐ 149 · C · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sunsky007007-tech/sky-memo) · 个人维护 · 中文 README

**ESP32-S3 墨水屏口袋语音记事本：录音转写并归类为日程/待办/笔记**

基于 Waveshare ESP32-S3-ePaper-1.54 的固件项目：按住 BOOT 键录音后上传至阿里百炼，经 qwen3-asr-flash 转写、qwen3.7-plus 按 JSON schema 分类为日历/待办/笔记，写入 SD 卡并由本地 Web 页面查看。支持断网时 pending 队列重试、基于卡内笔记的语音问答（TTS 本地播放）、五个 Wi-Fi 配置与空闲深睡。用 PlatformIO 编译烧录，密钥编译进固件或经 Web 页运行时替换。项目声明不开源，禁止复制/修改/再分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录音→ASR 转写→LLM 结构化归档（calendar/todo/note）全流程
- 断网录音暂存 pending 队列，每 30 秒重试且音频永不删除
- 基于卡内笔记的 Ask 问答与 TTS 本地缓存播放
- 本地 Web 页支持查看/下载/删改笔记与运行时换 API key

## 适用场景

- 随身口述日程与待办，自动归类到设备卡片
- 离线（如户外）录音，回联后自动补传归档
- 向设备语音提问今天或未来 7 天的安排

## 场景标签

`语音识别` `语音合成` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L3: Hold BOOT, speak, release. The audio goes to Alibaba Bailian, comes back as a
> L4: transcript, gets classified into a calendar entry, a todo or a plain note, and
> L12:                  +-> qwen3-asr-flash   ->  .txt        transcript
> L13:                  +-> qwen3.7-plus      ->  .meta.json  structured fields

## 星数曲线

```mermaid
xychart-beta
    title "sunsky007007-tech/sky-memo 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 100 --> 153
    line [104, 149]
```

2026-12-04 104 → 2026-12-05 149（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `32eeed777fe3` · [字段定义](../../DATASET.md)*
