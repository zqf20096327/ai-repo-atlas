# FURUYAN1234/nano-banana-pro

⭐ 26 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/FURUYAN1234/nano-banana-pro) · [官网](https://furuyan1234.github.io/nano-banana-pro/) · 个人维护

**面向漫画作者的 AI 自主四格漫画制作系统**

通过 Gemini API 与 OpenAI API 将角色参考资料和题材转化为台本、演技、镜头指示与图像指令的漫画制作辅助系统，支持 4–8 格彩色或黑白自由排版、跨页保持人物/道具/背景一致性、生成 PNG+JSON 保存。提供网页 demo（单页制作）与 Windows 本地应用（支持 MCP 多页制作），作者可查看并编辑各阶段产出，可选全自动连续生成模式。API 生成需自备密钥，费用另计。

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

- 从角色资料与题材生成台本、演技、镜头与图像指令的分阶段流程
- MCP 连接下跨页保留人物、道具、背景引用并输出 PNG+JSON
- 提供单版与五应用联动两种制作技能指南（PDF+ZIP）
- Windows 本地应用由启动器自动获取 Node.js 运行时

## 适用场景

- 从角色设定图出发自动生成完整四格漫画页
- 在台本、镜头、最终提示词各阶段人工审核修改
- 通过 MCP 让制作 AI 代理生成多页漫画作品

## 场景标签

`图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L9: MCP-compatible production AI can use this same manga engine to create multipage works in color or monochrome, carry 
> L13: An AI-assisted manga production and direction system that turns character references and a topic into a scenario, a
> L15: OpenAI and Gemini support free page composition with four to eight panels in color or monochrome. Full-auto can con

## 星数曲线

```mermaid
xychart-beta
    title "FURUYAN1234/nano-banana-pro 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-19"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 26, 26]
```

2026-11-20 22 → 2026-12-19 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3485d13d6c0e` · [字段定义](../../DATASET.md)*
