# fknMega/Aether

⭐ 190 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/fknMega/Aether) · [官网](https://aetheria.tools) · 个人维护

**桌面 AI OSINT agent：输入线索自动侦查并构建知识图谱**

Electron 桌面应用，接收姓名、邮箱、用户名、域名或照片作为输入，调用公开网络资源与约二十个内置模块（封装 maigret、subfinder、nuclei、nmap 等命令行工具）执行侦查，将结果实时写入可交互的力导向知识图谱，节点以形状区分选择器类型、以圆环区分确认状态。每轮对话编号形成可引用的证据日志。模型后端可选 Claude 订阅、OpenAI 兼容端点、Gemini 或本地 Ollama；内置 Safe/Ask/Full 三级权限控制，命令执行需确认，不做破解认证或绕过反爬。macOS/Windows 提供安装包，需 Node 18+，状态存于 JSON 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类模型后端可切换：Claude / ChatGPT 兼容端点 / Gemini / 本地 Ollama
- 约二十个内置模块，开关即安装所需命令行工具（Homebrew/pipx/go install 等）
- 力导向知识图谱：形状编码选择器类型、圆环编码确认状态
- Safe/Ask/Full 三级访问控制，命令全文展示后确认执行

## 适用场景

- 排查自己在公开网络上的信息暴露面
- 在授权的 CTF 或实验靶机上做侦查练习
- 为允许的调查目标整理账号、基础设施关联图谱

## 场景标签

`知识图谱` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L5: ### An AI OSINT agent that lives on your desktop.
> L8: web, reads the metadata, maps the infrastructure, and draws everything she finds into a knowledge graph that
> L85: **Three access levels, and one of them asks.** *Safe* is collection only — search, recon, the graph, and

## 星数曲线

```mermaid
xychart-beta
    title "fknMega/Aether 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 188 --> 191
    line [189, 190, 190]
```

2026-12-16 189 → 2026-12-23 190（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `81ce127e1ace` · [字段定义](../../DATASET.md)*
