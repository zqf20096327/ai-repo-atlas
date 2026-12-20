# WestWaters/hermes-live-translator

⭐ 23 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/WestWaters/hermes-live-translator) · [官网](https://hermes-agent.nousresearch.com/docs/plugins) · 组织维护

**本地实时语音翻译插件：通话中互相听到对方母语**

Hermes Agent 插件与桌面应用，在本地运行识别、翻译与语音合成流水线：支持约 100 种语言自动检测、201 种语言互译、23 种语言的本地声音克隆（5 秒采样），三种过程分开进程并行。可同时双向工作，作为虚拟麦克风接入 Zoom、Meet、Teams、Discord、OBS。默认内置模型，也可发现本机 Ollama/LM Studio/llama-server/vLLM 服务或使用已订阅的云端模型；Best 语音预设为非商业许可，模型下载约 6-9 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 听说译三进程流水线，落后时最高提速 30% 保持同步
- 本地声音克隆（23 种语言）与回声消除、多说话人分别配音
- 作为虚拟麦克风接入 Zoom/Meet/Teams/Discord/OBS，字幕页可作 OBS Browser Source
- 自动发现本机 Ollama/LM Studio/llama-server/vLLM 模型与已设 key 的云端订阅

## 适用场景

- 与不会彼此语言的人进行实时双向通话
- 观看或主持多语言会议时获得同声传译字幕
- 直播中给观众展示多语言实时字幕
- 在无网络环境下用本地模型翻译对话

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L14: Someone speaks Chinese. You hear Spanish, a couple of seconds later, in **their** voice. You answer in Spanish;
> L25: - **Your models, your choice:** built-in local models, anything running in Ollama / LM Studio / llama-server, or a 

## 星数曲线

```mermaid
xychart-beta
    title "WestWaters/hermes-live-translator 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-20"]
    y-axis "stars" 11 --> 24
    line [12, 15, 19, 20, 21, 22, 23, 23]
```

2026-11-22 12 → 2026-12-20 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ec6b9f064413` · [字段定义](../../DATASET.md)*
