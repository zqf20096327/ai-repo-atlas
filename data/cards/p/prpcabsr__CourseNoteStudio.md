# prpcabsr/CourseNoteStudio

⭐ 16 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/prpcabsr/CourseNoteStudio) · 个人维护 · 中文 README

**把大学课程视频转成结构化可打印 PDF 笔记的本地工具**

以 Node.js 运行、浏览器访问的本地应用：输入 B 站/YouTube 等视频链接或本地文件，逐秒分析画面追踪板书并在擦除前抓拍最完整一屏，用 sherpa-onnx + SenseVoice 本地转写语音，由 Qwen3-VL-4B 本地视觉模型识别板书，再经大模型整理排版成含 KaTeX 公式的 PDF。内置笔记内划选问 AI、AI 补充旁批、AI 审校、模糊搜索与可选本地向量库知识库问答。文本模型默认读取本机 DeepSeek Key，也可填任意 OpenAI 兼容接口。组件与模型合计约 3.5 GB，通过批处理脚本一键下载；生成 90 分钟课程约需 10–15 分钟。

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

- 板书增量抓拍 + 擦除检测，每块板书保留擦除前最完整的一屏
- 板书识别、语音转写全部本地运行，视频不上传
- AI 审校对公式与结论逐节复核，改动需过独立复核
- 可选 seekdb 本地向量库，把问答升级为跨笔记知识库检索

## 适用场景

- 把一学期的网课视频批量整理成可打印复习笔记
- 在板书被擦掉前抢救完整内容用于课后复习
- 对已生成的笔记划选提问、生成整章做题手册

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: 把一节大学课程视频（链接或本地文件）变成一份**完整、结构化、可打印的 PDF 课程笔记**。
> L7: > transcribes the audio locally, then has an LLM organise everything into notes — with a
> L196: |3|**听**视频音频|sherpa-onnx + SenseVoice 中文转写，带时间戳，标点恢复|✅|

## 星数曲线

```mermaid
xychart-beta
    title "prpcabsr/CourseNoteStudio 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-18", "2026-12-19", "2027-01-02"]
    y-axis "stars" 2 --> 17
    line [3, 13, 16, 16]
```

2026-11-13 3 → 2027-01-02 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a7e530b8357e` · [字段定义](../../DATASET.md)*
