# abundantbeing/hermes-browser-extension

⭐ 1,942 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/abundantbeing/hermes-browser-extension) · 个人维护

**为 Hermes Agent 提供浏览器侧边栏面板，接入网页上下文**

Chromium/Firefox 浏览器扩展（Manifest V3），为 Hermes Agent 运行时提供侧边栏客户端：读取活动网页上下文并通过本地网关、Hermes Cloud 或自托管远程网关发送。支持多 agent 群聊、文件附件、标签页截图、会话跟踪（Steer/Queue/Stop）、项目会话管理、上下文压缩、工具调用活动列表、朗读与草稿辅助等。Hermes Control 允许 agent 操作指定标签页，Chromium 上功能完整，Firefox 因缺少 debugger API 仅支持读取/导航/截图，不能点击或输入。需已安装 Hermes Agent 并配置 API 服务器密钥。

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

- Chromium 侧边栏/Firefox 侧栏客户端，连接本地网关、Hermes Cloud 或自托管远程网关
- Bot Mode 支持多 agent 群聊与个人资料编辑
- Hermes Control 支持标签页控制、后台任务标签页，风险操作需逐项批准
- 会话跟踪支持 Steer/Queue/Stop，上下文环形指示与 Compact context 压缩

## 适用场景

- 在浏览器侧边栏与本地 Hermes agent 对话并让 agent 看到当前页面
- 让 Hermes agent 代替用户点击、输入、操作指定标签页
- 多个 Hermes agent 在同一房间群聊回答问题
- 通过项目文件夹组织和管理 agent 会话

## 场景标签

`多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L31: Hermes Browser Extension is not a browser chatbot. It is a Chromium side panel or Firefox sidebar for the real Herm
> L64: ## Requirements
> L68: - Node.js 20+ to build the Chromium extension from source. `npm run build:firefox` is for local/dev Firefox builds 

## 星数曲线

```mermaid
xychart-beta
    title "abundantbeing/hermes-browser-extension 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1846 --> 1950
    line [1855, 1854, 1855, 1858, 1871, 1879, 1884, 1885, 1891, 1889, 1892, 1894, 1899, 1902, 1907, 1909, 1911, 1912, 1918, 1923, 1926, 1930, 1931, 1935, 1938, 1942]
```

2026-11-19 1,855 → 2026-12-18 1,942（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `21b6161e0a44` · [字段定义](../../DATASET.md)*
