# UnimeType/unimetype

⭐ 25 · Shell · 推送 2026-12-29 · [GitHub](https://github.com/UnimeType/unimetype) · [官网](https://unimetype.com) · 组织维护 · 中文 README

**为双语者提供免切换键盘的音标转文字输入法**

UnimeType 是跨 macOS、Windows、Linux、iOS、Android、ChromeOS 的输入法产品，本仓库为其社区门户、包管理器参考与公开 issue 跟踪器。键盘始终停留在 ASCII 布局，按 Caps Lock 或点按 Convert 将拼音/Romaji/Hinglish/Arabizi 等音标草稿就地转换为母语文字，保留英文词、URL、代码片段。桌面端支持通过本地 OpenAI 兼容运行时（LM Studio、Ollama、llama-server 等）实现零网络离线转换，并在 Hugging Face 发布 Apache-2.0 权重（0.8B/4B/9B，12 种语言 13 种模式）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ASCII 常驻布局，Caps Lock 触发就地整句转换
- 桌面端支持通过 OpenAI 兼容本地运行时 100% 离线转换
- Hugging Face 开放 Apache-2.0 权重与本地推理工具包及 Smoke-60 基准
- 提供 5 个语言对的免登录浏览器转换器

## 适用场景

- 在 Figma/Overleaf/Vim 中不丢单键快捷键地输入中/日/印地等文字
- 在 WhatsApp、Slack、微信间切换时无需猜测当前键盘布局
- 断网或隐私敏感环境下本地完成音标转母语文字

## 场景标签

 · 领域:输入法/效率工具

## 证据(README 行号)

> L28: UnimeType separates **typing** from **converting**: your keyboard stays in clean, predictable ASCII at all times, a
> L59: Desktop clients (`macOS`, `Windows`, `Linux`) support **100% offline on-device conversion** through any local OpenA
> L62: - **Apache-2.0 Weights on Hugging Face (`12` Languages / `13` Modes)**:

## 星数曲线

```mermaid
xychart-beta
    title "UnimeType/unimetype 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 27
    line [5, 7, 9, 11, 13, 14, 17, 18, 20, 21, 22, 23, 24, 23, 24, 25, 25]
```

2026-12-04 5 → 2027-01-02 25（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fca4fd4b2956` · [字段定义](../../DATASET.md)*
