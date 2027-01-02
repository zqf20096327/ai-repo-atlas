# vadimlitvimov-spec/ai-video-factory

⭐ 10 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/vadimlitvimov-spec/ai-video-factory) · 个人维护

**多智能体短视频生成工厂：从文本/链接自动产出带配音的 MP4 与图文轮播**

基于 Docker Compose 交付的本地部署视频生成系统：内含面板（React/TS）、编剧/编辑/导演等多角色 agent、本地配音、两套 Remotion 渲染工作室与成品 MP4 校验（vf-doctor）。文案可接 OpenAI/Gemini/Anthropic，配音可接 ElevenLabs，也可全本地运行；编剧 RAG 用本地 MiniLM(ONNX)+SQLite 索引。支持 YouTube 语音识别（Whisper CPU）、定时任务与 OAuth 发布到 YouTube/Instagram；云 GPU（RunPod/ComfyUI）需额外配置。许可证 MIT，定价类外部服务按用户资费计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地配音 + 两套 Remotion 工作室 + ffprobe 成品校验的端到端流水线
- 编剧/图形双 RAG：MiniLM 本地嵌入 + SQLite，按 skip_rate/reach 选取示例
- RunPod/ComfyUI GPU 卸载编排，带费用上限控制
- OAuth 2.0 连接 Instagram Business API 与 YouTube Data API 发布

## 适用场景

- 把一段文字自动拆分场景并渲染成 1080×1920 短视频
- 从 YouTube 链接提取语音生成新视频
- 制作 PNG/MP4 图文轮播包
- 按计划时间自动批量产出内容

## 场景标签

`多智能体` `视频生成` `AI 写作` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: Цех собирает короткие ролики и карусели из текста или по ссылке. В одной установке есть панель, сценарист, редактор,
> L37: |ИИ и голос|Запустите мастер подключения через `connect.cmd` в Windows или `python scripts/connect.py`. Выберите Op
> L68: |**RAG сценариста**|`services/broll-engine/tools/writer_rag.py`|Локальные эмбеддинги MiniLM (ONNX), SQLite-индекс, 

## 星数曲线

```mermaid
xychart-beta
    title "vadimlitvimov-spec/ai-video-factory 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 5, 6, 7, 8, 9, 8, 9, 10, 10]
```

2026-12-17 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `86be3a572182` · [字段定义](../../DATASET.md)*
