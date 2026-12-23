# abundantbeing/hermes-browser-extension

⭐ 1,953 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/abundantbeing/hermes-browser-extension) · 个人维护

**连接本地 Hermes Agent 运行时的浏览器侧边栏扩展**

由 Jon Komet 维护的社区扩展（MIT 许可），为 Nous Research 的 Hermes Agent 提供浏览器原生侧边栏客户端：读取当前网页上下文并发送给本地网关、Hermes Cloud 或自托管远程网关。支持 Bot Mode 多智能体群聊、文件附件、标签页截图、会话跟随（Steer/Queue/Stop）、项目会话管理、上下文压缩、推理力度调节、页面元素批注、朗读及 Hermes Control 标签页操作（Chromium 完整支持点击/输入，Firefox 仅限读取/打开/切换标签）。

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

- Hermes Control 通过 debugger 会话让 agent 点击/输入/滚动标签页（Chromium 完整，Firefox 受限）
- Bot Mode 多 agent 群聊与 agent 资料编辑
- 本地网关、Hermes Cloud、自托管远程网关三种连接方式
- 运行中会话的实时跟随与 Steer/Queue/Stop 控制

## 适用场景

- 在浏览器侧边栏直接与本地 Hermes Agent 对话并附带当前页面上下文
- 让 Hermes Agent 代为操作网页标签页（点击、输入、导航）
- 管理多个 agent 的群聊与项目会话

## 场景标签

`聊天机器人` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Browser-native side panel for Hermes Agent — connect active web context through a local gateway, Hermes Cloud, or a 
> L31: Hermes Browser Extension is not a browser chatbot. It is a Chromium side panel or Firefox sidebar for the real Herm
> L68: - Node.js 20+ to build the Chromium extension from source. `npm run build:firefox` is for local/dev Firefox builds 

## 星数曲线

```mermaid
xychart-beta
    title "abundantbeing/hermes-browser-extension 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1863 --> 1961
    line [1871, 1879, 1884, 1885, 1891, 1889, 1892, 1894, 1899, 1902, 1907, 1909, 1911, 1912, 1918, 1923, 1926, 1930, 1931, 1935, 1938, 1942, 1945, 1947, 1951, 1953]
```

2026-11-24 1,871 → 2026-12-23 1,953（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d87a2ab1a9ef` · [字段定义](../../DATASET.md)*
