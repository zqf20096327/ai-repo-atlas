# Transilent/Better-Vocaloid-Workflow-Assistant

⭐ 44 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Transilent/Better-Vocaloid-Workflow-Assistant) · [官网](https://vwa.transilent.dev) · 个人维护 · 中文 README

**Windows 歌声合成工作台，向 AI agent 开放本地 MCP 服务**

面向歌声合成翻唱与人声项目的桌面工作台，将前置（人声/伴奏分离、自动转谱、参考注入）与后置（审校快调、渲染 QA、人声修复、多轨混音、PV 交付、16+ 工程格式互转）步骤整合在同一工作区，默认写新文件不覆盖源工程。不捆绑商业声库与合成引擎，最终渲染仍在用户所选编辑器中进行。同时通过 PyPI 包 vwa-mcp 与注册表条目提供本地 MCP 服务（10 个工具、25+ song_ops 动作），供 AI agent 调用。仅支持 Windows 10/11 x64，AI 模型包为可选下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动转谱与人声分离，支持普通话/粤语/日语/英语歌词识别
- 读取并互转 SVP/VPR/ACEP/USTX/VSQX 等 16+ 工程与歌词格式
- 内置 16 轨实时混音器与 REAPER .rpp 导出
- 提供 vwa-mcp PyPI 包与 Agent Skill，支持 claude-code/codex/cursor 等客户端注册

## 适用场景

- 从音频或 B 站链接批量生成干声并自动转谱到所选歌声编辑器
- 在多个歌声合成工程格式之间做转换与审校修改
- 分离人声/伴奏后做多轨混音并导出 PV 成片
- 让本地 AI agent 通过 MCP 检查乐句、附加汉字、做转音 QA 与格式转换

## 场景标签

 · 领域:音乐制作/歌声合成工具

## 证据(README 行号)

> L43: > VWA does not bundle commercial voicebanks or synthesis engines. Final vocal rendering still runs in your chosen e
> L48:  - Dual top-level modes: **Auto-Transcribe from Audio** (local audio/video or Bilibili URLs, batch queue, arbitrary
> L91: VWA ships both a cross-platform pure-Python package **`vwa-mcp`** on PyPI and the Official MCP Registry (`io.github

## 星数曲线

```mermaid
xychart-beta
    title "Transilent/Better-Vocaloid-Workflow-Assistant 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 44]
```

2026-12-23 40 → 2027-01-02 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `119180fc66c3` · [字段定义](../../DATASET.md)*
