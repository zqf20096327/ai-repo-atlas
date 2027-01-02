# ReSerendipity/TTS-MultiModel

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ReSerendipity/TTS-MultiModel) · 个人维护 · 中文 README

**自托管多引擎 TTS 工作台：克隆/设计/配音一站式**

以 FastAPI + HTMX Web 界面统一编排六套本地 TTS 引擎（VoxCPM2、IndexTTS 2.5/2.0、Voicebox VC、Step-Audio-EditX、Breeze TTS 2），并提供 Edge-TTS 在线兜底。覆盖声音设计、零样本/极致声音克隆、多角色剧本配音、语音转换与音频编辑；提供 Web UI、CLI（含 --json 结构化输出）与 OpenAI 兼容 API 三种入口，SQLite 记录生成历史。代码 Apache-2.0 但不含模型权重，需自行下载并遵守各权重许可（部分引擎禁止商用）。支持 CUDA/MPS/CPU 后端与桌面安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六引擎声明式注册表统一编排，Edge-TTS 在线兜底
- Web UI / CLI / OpenAI 兼容 API 三种入口，CLI 输出单行 JSON
- 批量任务断点续跑，SQLite 记录全部生成历史
- 默认开启输出音频水印，商用模式可隐藏非商用引擎

## 适用场景

- 用少量参考音频克隆音色并批量生成配音
- 按剧本自动分配多角色音色做有声内容
- 通过 OpenAI 兼容接口把 TTS 接入自有脚本或 Agent

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L23: **TTS MultiModel** 是一个自托管的多引擎语音合成（TTS）平台。它把 VoxCPM2、IndexTTS 2.5、IndexTTS 2.0、Voicebox VC（OpenVoice）、Step-Audio-Edi
> L121: CLI 目前覆盖 VoxCPM2 的 design / clone / batch 三种模式；IndexTTS 合成、极致克隆、剧本工坊、音色库、语音转换与音频编辑、LoRA 训练等请使用 Web UI 或 HTTP API（含
> L123: **给 AI Agent / 脚本用（结构化输出）**：`generate` 等统一输出层命令，以及顶层 `design`（含 legacy 直调），加 `--json` 可输出单行 JSON 到 stdout（日志走 stde

## 星数曲线

```mermaid
xychart-beta
    title "ReSerendipity/TTS-MultiModel 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-28", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-28 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `744e2b9f7850` · [字段定义](../../DATASET.md)*
