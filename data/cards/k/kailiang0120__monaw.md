# kailiang0120/monaw

⭐ 91 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kailiang0120/monaw) · 个人维护 · 中文 README

**Windows 桌面 AI Agent：文件、浏览器与桌面自动化助手**

基于 Electron/React/Python 3.11 的开源 Windows 助手，覆盖本地文件与代码编辑、Shell 命令、Chrome 扩展浏览器自动化、通过 UI Automation 控制树操作 Windows 应用、CSV/XLSX 报表对比与可调度 playbook。模型可自选：OpenAI API、ChatGPT 账号、Google Gemini API 或本地模型。数据（聊天、设置、记忆、工件）默认存于本地 %USERPROFILE%\.monaw，密钥用 Windows 数据保护加密。支持 MCP 工具、任务调度、Telegram 远程输入与四档权限/沙箱设置。仅支持 Windows 10/11，安装包未签名需校验 SHA-256。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 UI Automation 控制树操作 Windows 应用，无可用控件时截屏
- Chrome 扩展浏览器自动化，支持后台窗口与只读预览
- 本地 CSV/XLSX 报表按 SKU 对比并标记不确定匹配，无需模型 key
- 支持 MCP 服务器（stdio/Streamable HTTP）与任务调度

## 适用场景

- 自动化 Chrome 浏览器与 Windows 桌面应用操作流程
- 对比店铺与仓库的本地库存报表并保存为可调度工作流
- 在本地工作区中让 AI 读写项目文件并运行命令

## 场景标签

`AI 助手` `浏览器自动化` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A Windows assistant for files, browsers, and desktop workflows.
> L60: |**Choose your model**|Connect an OpenAI API key, sign in with your ChatGPT account, use a Google Gemini API key, o

## 星数曲线

```mermaid
xychart-beta
    title "kailiang0120/monaw 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2027-01-01"]
    y-axis "stars" 88 --> 92
    line [89, 90, 91, 91]
```

2026-12-02 89 → 2027-01-01 91（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `87d593a80fc4` · [字段定义](../../DATASET.md)*
