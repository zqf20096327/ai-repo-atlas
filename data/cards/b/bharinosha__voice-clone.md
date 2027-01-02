# bharinosha/voice-clone

⭐ 333 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/bharinosha/voice-clone) · [官网](https://bharinosha.github.io/voice-clone/) · 个人维护

**本地开源语音工作室：克隆/设计音色并合成语音**

本地优先的 AI 语音工作室，功能覆盖声音克隆（短样本克隆音色）、音色设计（按描述生成）、配音与有声书（长文本分段合成导出）、听写与转录（语音与文字互转），支持 646 种语言的多语言 TTS。架构为 Electron 桌面前端 + Python/FastAPI 后端 + 推理引擎 + CLI + MCP server，默认本机推理，可选 GPU 加速，可运行于桌面、服务器、手机和平板。通过 git clone 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 短样本声音克隆与描述式音色设计
- 长文本分段合成的配音/有声书导出
- 646 种语言的多语言 TTS，语音↔文字听写与转录
- Electron 桌面 + FastAPI 后端 + CLI + MCP server，本地优先推理

## 适用场景

- 用自己录制的短样本克隆音色并合成语音
- 把长文本批量合成配音或有声书导出
- 在无网环境本机做语音识别与转写

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L15: 一个本地优先的 AI 语音工作室：**克隆声音、设计音色、配音、听写、转录、有声书**，支持 646 种语言。
> L16: Electron 桌面前端 + Python 后端（FastAPI）+ 推理引擎 + CLI + MCP server。

## 星数曲线

```mermaid
xychart-beta
    title "bharinosha/voice-clone 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 330 --> 332
    line [331, 331]
```

2026-12-30 331 → 2027-01-02 331（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e7948d4e17f9` · [字段定义](../../DATASET.md)*
