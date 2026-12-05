# hugohe3/ppt-master

⭐ 82,398 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/hugohe3/ppt-master) · [官网](https://hugohe3.github.io/ppt-master-examples/) · 个人维护 · 中文 README

**让 AI 从文档或主题生成原生可编辑 PPTX 的工作流**

以工作流（skill）形式运行在任何具备 agent 能力的 AI 工具中：用户在聊天里给出主题或源文件，工具在本机完成分析、逐页设计与导出，生成原生可编辑的 .pptx（母版、原生形状、数据图表与表格、过渡动画、旁白音频）。除 AI 模型调用及可选的搜索/图像/语音服务外，全部流程在本地运行。需要自行安装 Python 并自担模型 token 成本；SmartArt 为有意省略项，低成本模型的输出质量有差距。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 36,25 位贡献者
- 涨星:近 1 天 **+511**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 生成原生 PowerPoint 对象：母版、形状、数据图表/表格，而非文本框或贴图
- 支持从自有 .pptx 模板生成、填充旧模板保留设计、为成品添加动画与旁白
- 数据本地处理，任何 agent 型 AI 工具均可驱动，无平台锁定
- 非 .docx 等旧格式需可选安装 Pandoc

## 适用场景

- 把 PDF/DOCX 资料一键变成可在 PowerPoint 里继续编辑的演示文稿
- 从参考资料提炼可复用的品牌/版式模板
- 为已完成的 PPT 补充原生过渡、动画和旁白

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L73: In practice, it runs as a workflow ("skill") inside any agent-capable AI tool: ask in chat — "make a deck from this
> L81: - **No platform lock-in** — any agent-capable AI tool can drive it; Kimi, Gemini, GPT, Claude, and other models all
> L87: > `harness + model = agent` — PPT Master only owns the workflow; the model sets the ceiling. Recommended: **Kimi K3

## 星数曲线

```mermaid
xychart-beta
    title "hugohe3/ppt-master 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 65870 --> 83900
    line [72074, 67372, 74877, 75621, 75951, 76280, 76584, 76833, 77155, 77524, 77926, 78284, 78605, 78860, 79068, 79268, 79579, 80187, 80496, 80773, 80964, 81188, 81498, 81916, 82178, 82398]
```

2026-11-02 72,074 → 2026-12-05 82,398（+10,324）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `58f08667aaf9` · [字段定义](../../DATASET.md)*
