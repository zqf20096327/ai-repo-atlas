# joyfulneurob/SLB-Agent-open-source

⭐ 8 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/joyfulneurob/SLB-Agent-open-source) · 个人维护 · 中文 README

**本地运行的桌面 AI Agent，接入多厂商模型读写文件执行命令**

基于 Electron 的桌面 AI Agent，通过 API Key 接入 30+ 家模型厂商（OpenAI 兼容/Anthropic/Gemini 三协议，含 Ollama、LM Studio 本地模型），挂载文件夹后可读代码、改文件、执行命令、联网检索。提供 20 个宿主工具、18 个渗透测试插件、167 个技能包与本地知识库，权限模式分四档，写文件前展示 Diff，支持检查点回滚与上下文压缩。定位为学习研究与授权安全测试用途，附带 DISCLAIMER。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三协议接入 30+ 家厂商与本地模型（Ollama/LM Studio）
- 20 个宿主工具 + 18 个渗透插件 + 167 个技能包
- 四档权限模式，写文件前展示 Diff，支持检查点回滚
- MCP 插件支持 stdio/HTTP/SSE，可导入 Claude Desktop/Cursor 配置

## 适用场景

- 本地挂载代码库让 Agent 读代码、改文件、跑命令
- 在获得书面授权的前提下做安全攻防测试
- 接入自己已有 API Key 的各家模型统一使用
- 管理 MCP 插件与 Markdown 技能包扩展 Agent 能力

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L3: **一个核心，接入所有 AI** —— 运行在本地的桌面 AI Agent，支持 Windows、macOS 与 Linux。
> L7: 用 API Key 接入任意模型（30+ 家国内外厂商、本地模型、各类中转站），挂载一个文件夹，让它读代码、改文件、跑命令、联网查资料，把任务真正做完。

## 星数曲线

```mermaid
xychart-beta
    title "joyfulneurob/SLB-Agent-open-source 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-18 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `750891be6048` · [字段定义](../../DATASET.md)*
