# Kirby54/whale

⭐ 4 · JavaScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Kirby54/whale) · 个人维护

**面向交易者的本地优先日志与知识库，AI 从笔记作答**

基于 Tauri 的 Windows 桌面应用：交易日志以纯 Markdown 文件存储，提供 3D 鲸鱼形知识图谱、Obsidian 风格编辑器、交易仪表盘（胜率、R、权益曲线）、市场分析终端（图表、画图工具、统计面板、筛选器）与券商 CSV 导入。AI 部分：以 Anthropic API（自备密钥）或本地 Ollama 作为可选后端，将相关笔记与统计数据发送给所选模型回答问题，并在图谱中高亮匹配笔记；另有一键 AI 分类笔记功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D 鲸鱼形知识图谱，按语义本地排布笔记点与链接线
- AI 问答支持 Claude（Anthropic API）或 Ollama 本地推理双后端
- 市场终端：蜡烛图、Fibonacci/VWAP/RSI 等指标、VaR/Sharpe/Hurst 统计面板
- 导入 Obsidian/Notion 笔记、ChatGPT/Claude 对话与券商交易 CSV

## 适用场景

- 记录交易日志并按 setup/资产统计胜率与 R 表现
- 用本地 Ollama 模型对自己的笔记做问答且数据不出本机
- 输入 Bloomberg 风格命令查看行情图表、公司与宏观数据

## 场景标签

`知识库管理` `知识图谱` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L9:  Platform: Windows
> L12:  AI: Claude or Ollama
> L98: To answer, Whale sends the chosen provider your statistics and the notes relevant to the question. With Ollama, not

## 星数曲线

```mermaid
xychart-beta
    title "Kirby54/whale 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-17"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-17 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `dd08e0ce118f` · [字段定义](../../DATASET.md)*
