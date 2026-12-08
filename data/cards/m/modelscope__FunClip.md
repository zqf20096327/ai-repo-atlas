# modelscope/FunClip

⭐ 6,679 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**给视频创作者提供语音识别与 LLM 辅助的本地视频剪辑工具**

本地部署的自动化视频剪辑工具：调用 FunASR Paraformer 系列模型对视频做语音识别并生成时间戳，用户从识别结果中选取文本片段或说话人 ID，即可导出对应视频片段与完整/片段 SRT 字幕。内置中文热词定制（SeACo-Paraformer）与 CAM++ 说话人识别；LLM 辅助剪辑可通过 OpenAI 兼容网关（OrcaRouter/Cheaper Inference/OpenRouter）调用，需自备 API key。通过 Gradio 提供 Web 界面，也可部署在服务器经浏览器访问；可选 MOSS-Transcribe-Diarize 后端经本地 vLLM 服务处理长音频。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成 Paraformer-Large 中文语音识别与一体化时间戳预测
- SeACo-Paraformer 热词定制与 CAM++ 说话人识别剪辑
- 多段自由剪辑，自动输出完整与片段 SRT 字幕
- Gradio 本地界面，默认不开放公网分享、无需 LLM key

## 适用场景

- 从访谈或口播视频里按台词片段剪辑出短片
- 按说话人 ID 剪出某个发言者的所有片段
- 为剪辑出的视频自动烧录中文字幕
- 用 LLM 从转录文本中选取片段做辅助剪辑

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L20: - 🔥Try AI clipping using LLM in FunClip now.

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6495 --> 6695
    line [6511, 6535, 6541, 6544, 6549, 6551, 6562, 6567, 6571, 6577, 6592, 6605, 6616, 6622, 6625, 6636, 6645, 6648, 6650, 6652, 6654, 6665, 6668, 6670, 6671, 6679, 6679]
```

2026-11-08 6,511 → 2026-12-08 6,679（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `14a5e1940a45` · [字段定义](../../DATASET.md)*
