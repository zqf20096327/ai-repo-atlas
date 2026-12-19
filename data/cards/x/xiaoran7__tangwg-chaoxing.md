# xiaoran7/tangwg-chaoxing

⭐ 3 · JavaScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/xiaoran7/tangwg-chaoxing) · [官网](https://github.com/xiaoran7/tangwg-chaoxing#readme) · 个人维护 · 中文 README

**给超星/智慧树网课用户的 AI 答题与听力转写油猴脚本**

基于上游开源脚本二次重构的 Tampermonkey/ScriptCat 用户脚本，配套可选 FastAPI 题库代理。功能：浏览器直连任意 OpenAI 兼容 /v1/chat/completions 端点或自建代理作答，双路（temperature 0.0/0.3）并行复核、分歧时第 3 路仲裁；听力题支持多模态模型直听或 DIY STT 转写（OpenAI 兼容与 Deepgram REST 两种协议）；模型名含 flash 时自动设 reasoning_effort=high。已移除上游商业题库与卡密绑定。声明仅供学习与测试用途，MIT 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免部署浏览器直连任意 OpenAI 兼容端点，或自建 FastAPI+SQLite 代理
- 双路并行作答 + 第 3 路专家仲裁机制
- 听力题两条链路：input_audio 直听 / Deepgram·OpenAI 兼容 STT 转写
- flash 模型自动设置 reasoning_effort=high，离线测试套件 142+ 断言

## 适用场景

- 给学习通/智慧树网课页面自动作答章节与作业题
- 英语听力复合大题先转写音频再由模型选答
- 多人共享题库代理缓存、避免浏览器明文存上游 Key

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: > **完全自托管 / 免代理双链路 LLM + DIY STT 网课辅助油猴脚本与 FastAPI 题库代理**
> L52:  - 填入以 `/v1`（或 `/vN`）结尾的地址 → **浏览器直连模式**，直接由 `GM_xmlhttpRequest` 调用任意 OpenAI 兼容 `/v1/chat/completions` 与 `/v1/model
> L63:  - **OpenAI 兼容**（`/v1/audio/transcriptions`，`Bearer` 鉴权，兼容硅基流动、Groq、本机回环 Whisper 等）；

## 星数曲线

```mermaid
xychart-beta
    title "xiaoran7/tangwg-chaoxing 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e2bffbfd8d5a` · [字段定义](../../DATASET.md)*
