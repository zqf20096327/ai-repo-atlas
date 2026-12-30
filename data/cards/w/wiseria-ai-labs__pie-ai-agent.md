# wiseria-ai-labs/pie-ai-agent

⭐ 101 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/wiseria-ai-labs/pie-ai-agent) · [官网](https://pie.chat) · 组织维护 · 中文 README

**Chrome 侧边栏 AI 浏览器 agent：读页面/填表单/自动执行任务**

开源的 Chrome 浏览器 AI agent 扩展，驻留侧边栏，按自然语言任务在页面上执行读取、点击、输入、切换标签等操作；支持读取网页与 PDF、表单填写、数据提取导出 CSV、多标签整理、网页搜索、富文本编辑器输入、可复用 Skills 与定时任务。模型接入采用 BYOK（11 家提供商，密钥本地加密）或官方订阅两条路径；可选 Pie Link 伴生程序连接本地脚本与 AI 编码工具。无遥测，仅接受 issue 不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 侧边栏 agent 在当前页面上执行读取/点击/输入/切标签等操作
- BYOK 支持 11 家提供商，密钥设备端加密，BYOK 路径不经 Pie 服务器
- Skills 可录制并回放为 /command，支持定时后台任务
- Pie Link 可运行本地脚本并交接给 Claude Code/Codex/Cursor

## 适用场景

- 用自然语言让 AI 替我填写网页表单
- 从多个打开的标签页汇总信息并导出 CSV
- 把长文章或 PDF 丢给它总结提问
- 把重复网页操作录制成可复用的 Skill 定时执行

## 场景标签

`浏览器自动化` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Pie is a free, open-source AI browser agent for Chrome. It lives in the side panel and does tasks for you: reads pa
> L28: Pie is an AI assistant that *uses* your browser, not just chats in it. It
> L31: page in front of you — reading, clicking, typing, switching tabs — so you don't

## 星数曲线

```mermaid
xychart-beta
    title "wiseria-ai-labs/pie-ai-agent 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-30"]
    y-axis "stars" 96 --> 102
    line [97, 98, 99, 101, 101]
```

2026-12-01 97 → 2026-12-30 101（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c4173bb577ef` · [字段定义](../../DATASET.md)*
