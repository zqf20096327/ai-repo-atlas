# hauhaut/Knowledge-Wizard

⭐ 10 · JavaScript · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/hauhaut/Knowledge-Wizard) · 个人维护

**浏览器侧栏问答扩展：对页面/文件/视频提问并核验引用出处**

Chrome/Firefox 侧栏扩展，用户可跨打开的标签页、PDF、表格和视频提问，回答附带引用；点击引用可查看原文段落、表格单元格或视频时间戳，并按匹配程度给出 ✓/≈/✗ 标记。模型可接入本地运行时或托管服务商 API，Local only 模式可阻止托管回退。另有摘要、闪卡（可导出 Anki）、音频概览、网络检索等功能。通过浏览器开发者模式加载安装，个人与非商业用途免费，商业用途需联系作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用核验：逐条比对回答引文与原文，输出 ✓/≈/✗ 标记
- 支持 Ollama/LM Studio/llama.cpp/vLLM/SGLang 本地模型与托管 API 两种接入
- Local only 模式将模型请求限制在本机或本地网络
- 闪卡导出 Anki、音频概览、/proscons 等工作流

## 适用场景

- 对照产品规格页与评测文章提问，核对评测者实测的说法
- 把教材章节 PDF 做成摘要和闪卡复习
- 对长报告生成音频概览在通勤时收听
- 离线/本地环境下用本地模型处理文档且不出网

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L30: - **Local** · If you're running Ollama, LM Studio, llama.cpp, vLLM or SGLang on this computer, look for **Use it** 
> L82: **Workspace → Local only** keeps model requests on your computer or network and blocks hosted fallbacks.
> L95: Knowledge Wizard is free to use, modify and share for personal and other noncommercial purposes. For commercial use

## 星数曲线

```mermaid
xychart-beta
    title "hauhaut/Knowledge-Wizard 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-23"]
    y-axis "stars" 6 --> 11
    line [7, 8, 10, 10]
```

2026-12-14 7 → 2026-12-23 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `62cdebb0e7a9` · [字段定义](../../DATASET.md)*
