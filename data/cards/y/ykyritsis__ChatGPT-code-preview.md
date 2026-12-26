# ykyritsis/ChatGPT-code-preview

⭐ 117 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ykyritsis/ChatGPT-code-preview) · 个人维护

**为 ChatGPT 代码块添加实时预览的 Chrome 扩展**

Manifest V3 的 Chrome 扩展，用 MutationObserver 监视 ChatGPT 页面中新注入的 HTML/CSS/JavaScript 代码块，在回复旁注入可拖拽调整大小的预览面板，将代码写入 iframe 的 srcdoc 中实时渲染。提供 Preview/Code 标签切换、整段复制与按扩展名下载。无构建步骤、无后台服务、无网络代码，仅一个内容脚本加样式表。作者声明针对 2024 年 7 月的 ChatGPT 界面编写，属参考实现快照，新版页面布局可能需更新选择器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MutationObserver 监测新代码块并注入 iframe 实时预览
- Preview/Code 双标签切换，支持复制与按扩展名下载
- 无构建步骤、无后台服务，三个文件即可加载运行
- 面板可拖拽调整大小，纯 DOM 实现

## 适用场景

- 在 ChatGPT 里直接查看生成的网页布局或图表效果
- 不想把代码粘贴到别处就能验证交互小部件
- 对比渲染结果与源码时切换标签页

## 场景标签

 · 领域:开发者工具/浏览器扩展

## 证据(README 行号)

> L6: A Chrome extension that turns HTML, CSS and JavaScript code blocks into resizable live previews, right beside the re
> L53: A `MutationObserver` watches the conversation for new code blocks. For each one, the content script injects a small

## 星数曲线

```mermaid
xychart-beta
    title "ykyritsis/ChatGPT-code-preview 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 116 --> 118
    line [117, 117]
```

2026-11-27 117 → 2026-12-26 117（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9963d810183d` · [字段定义](../../DATASET.md)*
