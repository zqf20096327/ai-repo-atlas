# djethino/UnityGameTranslator

⭐ 30 · C# · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/djethino/UnityGameTranslator) · [官网](https://unitygametranslator.asymptomatikgames.com/) · 个人维护

**给 Unity 游戏玩家提供本地 AI 实时汉化/翻译的 Mod**

以 BepInEx/MelonLoader Mod 形式安装到任意 Unity 游戏的翻译工具：游玩时逐条翻译游戏显示的文本，或由 UGT Manager 在游玩前从游戏文件预生成翻译（Smart，beta）。后端可选本地 AI 服务器（Ollama、LM Studio，经 Vulkan 覆盖 NVIDIA/AMD/Intel GPU）、任何 OpenAI 兼容在线服务、Google Translate、DeepL，也可仅用社区共享的翻译缓存。配套字体替换与回退、右到左书写系统、UI 排除规则、图片文字替换、Main/Branch/Fork 协作与 H/V/A/S 翻译标签体系，支持 Windows/macOS/Linux，带反作弊检测（拒绝安装）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 运行时逐条翻译与游玩前 Smart 预生成两种模式
- 多后端：本地 AI（Ollama/LM Studio）、OpenAI 兼容云服务、Google Translate、DeepL、社区下载
- 字体系统覆盖 TextMeshPro/UI.Text/UI Toolkit，支持 CJK、阿拉伯语等回退字体与右到左文本
- 社区协作：翻译分享、SSE 实时同步、三方合并与 Main/Branch/Fork 流程

## 适用场景

- 游玩不支持我的语言的 Unity 游戏时实时翻译文本
- 无网络或不想付 API 费用时用本地模型完全离线翻译
- 与社区协作维护并分享某个游戏的翻译
- 给含图片文字的游戏替换贴图中的文本

## 场景标签

 · 领域:游戏/本地化工具

## 证据(README 行号)

> L12: A mod that players install into any Unity game to play it in their language — the game doesn't need to support it, 
> L24: - **Multiple backends** — community downloads only, free local AI, or online services with your own key (OpenAI-com
> L34: |**AI (LLM)**|Any OpenAI-compatible server — local or cloud (Ollama, LM Studio, Groq, Gemini, OpenAI, OpenRouter, a

## 星数曲线

```mermaid
xychart-beta
    title "djethino/UnityGameTranslator 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 29 --> 32
    line [30, 31, 30, 30]
```

2026-12-03 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b52d7396a21b` · [字段定义](../../DATASET.md)*
