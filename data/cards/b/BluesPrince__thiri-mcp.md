# BluesPrince/thiri-mcp

⭐ 14 · JavaScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/BluesPrince/thiri-mcp) · [官网](https://mcp.thiri.ai) · 个人维护

**为 AI 代理提供确定性音乐理论计算的 MCP 服务器与 API**

THIRI MCP 将确定性和弦理论引擎（基于 ℤ/12 的音级集合理论）封装为托管的 MCP 服务器和 REST API，供 Claude、Cursor 等 AI 代理调用。提供 5 个工具：和弦分析、罗马数字分析、voicing 生成与 voice-leading 评分、8 种技巧的重新和声化、自然语言乐队指挥生成 MIDI。核心卖点是结果计算得出而非 LLM 猜测（如 Coltrane changes 输出确定）。免费 API key 经 build.thiri.ai/keys 获取，托管方式免安装，也可通过 npx 本地运行；另有本地 conductor/composition 伴生 MCP 服务器支持服务端 Csound 渲染为 WAV。许可证为 PolyForm Noncommercial 1.0.0，仅限非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个 MCP 工具：analyze_chord / resolve_chord / generate_voicing / reharmonize / conduct_band
- reharmonize 支持 8 种技巧，包括 Coltrane changes、tritone sub、backdoor 等
- 同一引擎提供 REST API（/v2/analyze 等五个端点），无需 MCP 即可用
- 本地 conductor MCP 支持服务端渲染音频（v0.5.0 起无需本地装 Csound）

## 适用场景

- 让 Claude/Cursor 代理分析和弦进行并输出罗马数字和声分析
- 对 Suno/Udio 等生成结果做和弦校验与重新和声化
- 通过自然语言指挥生成乐队编排与 MIDI/Audio

## 场景标签

 · 领域:音乐/创意工具

## 证据(README 行号)

> L12: **Give your AI real music theory.** THIRI is the deterministic **music theory MCP server + API** for AI builders — 
> L14: LLMs hallucinate music theory: wrong notes, fake roman numerals, voicings that don't voice-lead. THIRI is a **deter

## 星数曲线

```mermaid
xychart-beta
    title "BluesPrince/thiri-mcp 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `23b644c88cc7` · [字段定义](../../DATASET.md)*
