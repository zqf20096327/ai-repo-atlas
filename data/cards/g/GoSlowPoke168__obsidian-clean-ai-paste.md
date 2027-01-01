# GoSlowPoke168/obsidian-clean-ai-paste

⭐ 17 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/GoSlowPoke168/obsidian-clean-ai-paste) · 个人维护

**Obsidian 插件：自动清理 AI 聊天粘贴文本为规范 Markdown**

面向 Obsidian 用户的插件，拦截粘贴事件，将剪贴板 HTML 转为原生 Markdown 并按可定制规则清理 AI 聊天界面（ChatGPT、Claude、Gemini 等）复制的内容。处理空白行归一化、去 emoji、去除追踪参数、标题去加粗与降级、LaTeX 定界符转换、代码块语言标签识别与修复、表格与引用填充等；支持旁路粘贴（Ctrl+Shift+V）保留原始文本、Debug 三面板预览、AI 隐藏签名标记。安装来自社区插件商店或手动放置文件，兼容 Obsidian 0.15.0+ 桌面与移动端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截粘贴事件并调用 Obsidian 内置引擎做 HTML→Markdown 转换
- LaTeX 定界符转换与 KaTeX/MathML 已渲染数学重建为 $/$$
- 代码块智能修复：浮动语言标签绑定、重复标签去除、XML/HTML 自动围栏
- Debug/Preview 三面板（plain/html/格式化输出）辅助排障与反馈

## 适用场景

- 把 ChatGPT/Claude 对话内容整理成 Obsidian 笔记
- 批量去除 AI 文本中的 emoji、多余空行与追踪链接参数
- 修复 AI 回复里损坏的代码块与数学公式格式

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: **Clean AI Paste** is an Obsidian plugin designed to automatically clean up and format text pasted from AI chatbots 
> L9: When you copy text from an AI web interface, the result in Obsidian is often cluttered with excessive blank lines, m
> L87: 3. **HTML → Markdown conversion** — Reads `text/html` from the clipboard and converts it to native Markdown using O

## 星数曲线

```mermaid
xychart-beta
    title "GoSlowPoke168/obsidian-clean-ai-paste 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `028d8792218b` · [字段定义](../../DATASET.md)*
