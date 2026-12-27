# hawerjamon/ai-character

⭐ 274 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/hawerjamon/ai-character) · [官网](https://hawerjamon.github.io/ai-character/) · 个人维护

**AI 角色卡设计 CLI：生成并导出角色扮演提示词**

面向角色扮演/陪伴类 agent 的角色卡工具集：提供角色卡 schema 与校验器、提示词/背景故事生成器，以及 JSON 格式角色卡导出；README 明确说明不调用 LLM，仅构建卡片与提示词。通过 git clone 源码并 pip 安装依赖后以 Python 模块方式运行，另有在线网站提供卡片预览、校验与 JSON 导出，附教育用途免责声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色卡 schema 与校验器
- 提示词/背景故事生成器
- JSON 角色卡导出
- 在线卡片预览与校验网站

## 适用场景

- 为角色扮演 agent 设计标准化角色卡
- 导出 JSON 卡片供其他系统使用
- 校验角色卡字段是否符合 schema

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9:  AI character toolkit: build character cards (name, traits, voice, scenario) and export prompts for roleplay agents.
> L39: **Does it call an LLM?** — No — it builds cards and prompts.

## 星数曲线

```mermaid
xychart-beta
    title "hawerjamon/ai-character 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 300
    line [11, 175, 176, 274, 274]
```

2026-12-21 11 → 2026-12-27 274（+263）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d0433f1df1e9` · [字段定义](../../DATASET.md)*
