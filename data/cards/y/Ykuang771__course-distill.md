# Ykuang771/course-distill

⭐ 6 · Python · 推送 2026-12-27 · [GitHub](https://github.com/Ykuang771/course-distill) · 个人维护 · 中文 README

**给大学生：把课程录播/PPT 提取蒸馏成考纲复习材料**

两阶段流水线工具：阶段一在本地用 CLI 执行音视频拉取、五档硬件自适应的 ASR 转写、PPT OCR 与时间轴多模态对齐；阶段二由 AI Agent 跨讲精读，产出 AI上下文.md、期末考试TIP.md、转译稿压缩包与课件资料目录四件套。原生支持复旦 iCourse 的自动认证/WebVPN 切换/多账号加密绑定，也可通过 fetch-local 处理任意本地音视频。模型权重从 ModelScope 预拉取，凭据不入库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地五档硬件自适应 ASR（Qwen3-ASR/SenseVoice-ONNX/sherpa-onnx）
- PPT 翻页时间戳与语音段落的时间轴内联对齐
- 复旦 iCourse 原生适配：UIS 认证、TOTP 2FA、WebVPN 自动切换
- 提供 SKILL.md 供 AI Agent 一句话调用提取与蒸馏阶段

## 适用场景

- 批量转写整学期课程录播并生成时间轴对齐稿
- 期末把课件真题塞进去重新蒸馏出减负复习 TIP
- 处理任何学校的本地录音录屏与 PDF/PPTX 课件

## 场景标签

`语音识别` `OCR` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: **AI-First 大学课程「提取 + 蒸馏」引擎 —— 原生支持复旦 iCourse（自动认证/WebVPN/多账号绑定）与任意本地音视频。**
> L30: |**⚙️ 阶段一：提取**|**Extraction**|本地 CLI + CPU/GPU 算力|音视频拉取/解码、PPT 翻页去重与 **OCR**、PDF/PPTX 原生提取、五档自适应 **ASR 语音转译**、**时间轴
> L31: |**🧪 阶段二：蒸馏**|**Distillation**|AI Agent（多子代理跨讲精读）|**把提取出的全部信息拿来用**：跨讲并行精读、视觉复核关键图表、可选挂载 MCP 补充作业/考务、消解前后讲矛盾与勘误、按真实考

## 星数曲线

```mermaid
xychart-beta
    title "Ykuang771/course-distill 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-27 4 → 2026-12-31 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6a72e8827449` · [字段定义](../../DATASET.md)*
