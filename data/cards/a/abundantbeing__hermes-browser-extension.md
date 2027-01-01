# abundantbeing/hermes-browser-extension

⭐ 1,985 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/abundantbeing/hermes-browser-extension) · 个人维护

**连接本地 Hermes Agent 运行时的浏览器侧边栏客户端扩展**

由社区成员 Jon Komet 维护的 Chromium/Firefox 扩展，为 Hermes Agent 运行时提供浏览器原生侧边栏界面：读取当前页面上下文、通过本地 gateway、Hermes Cloud 或自托管远程 gateway 三种方式接入，复用 Hermes 已配置的模型、工具、技能、会话、记忆与 MCP 服务器。支持多 agent 切换、群聊、文件附件预览、截图、页面标注评论、工具调用展示、会话跟随与上下文压缩。Firefox 上 Hermes Control 受限（可读页面/管理标签但不能点击输入）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chromium 侧边栏与 Firefox 侧栏双支持，Manifest V3
- 三种连接方式：本地 gateway / Hermes Cloud / 自托管远程 gateway
- 页面截图（区域/可见/整页拼接）与页面元素评论标注
- 工具调用、思考过程、上下文窗口环与推理力度选择的可视化

## 适用场景

- 在浏览器侧边栏直接与本地 Hermes Agent 会话并让 agent 操作页面
- 让 agent 携带当前网页上下文回答问题
- 管理多个 Hermes gateway 连接与多 agent 群聊

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: Hermes Browser Extension is not a browser chatbot. It is a Chromium side panel or Firefox sidebar for the real Herm
> L3: Browser-native side panel for Hermes Agent — connect active web context through a local gateway, Hermes Cloud, or a 

## 星数曲线

```mermaid
xychart-beta
    title "abundantbeing/hermes-browser-extension 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1885 --> 1994
    line [1894, 1899, 1902, 1907, 1909, 1911, 1912, 1918, 1923, 1926, 1930, 1931, 1935, 1938, 1942, 1945, 1947, 1951, 1953, 1954, 1955, 1958, 1962, 1965, 1980, 1985]
```

2026-12-02 1,894 → 2027-01-01 1,985（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `36b66ff9ea17` · [字段定义](../../DATASET.md)*
