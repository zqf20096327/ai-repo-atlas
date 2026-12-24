# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 1,047 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护

**把 Gemini 网页版/AI Studio 订阅接入本地 MCP 工具的 Chrome 扩展**

基于 MCP SuperAssistant v0.7.3 的社区增强分支 Chrome 扩展：将 Google AI Studio 与 Gemini 网页对话连接到本地项目与 MCP 服务器，读取/编辑本地文件、运行 shell 命令并自动执行多轮工具调用循环。内置 Compact 指令控制上下文、可选 RTK 压缩终端输出，提供 WebCodex 集成与 Windows/macOS/Linux 启动脚本。零构建 .zip 安装，无 Git/pnpm；使用 npx 代理时需 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轮工具调用循环：批量并发与超过 60 秒的调用、阻止历史回放与陈旧结果
- WebCodex 集成：本地项目文件夹以 MCP 工具形式暴露（读文件、搜代码、跑命令）
- RTK 可选压缩裁剪搜索/测试/构建等冗长 CLI 输出
- 简体中文与英文 UI，跨站点 Custom Instructions 持久化与导入导出

## 适用场景

- 复用 Gemini 订阅/AI Studio 免费额度驱动本地编码代理，不付额外 API 账单
- 在浏览器聊天界面中自动读写本地代码并运行构建与测试
- 接入任意标准 MCP 服务器扩展聊天页面的工具能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Turn your Google AI Studio and Gemini Web subscription into a hands-free local AI coding agent with zero API-billin
> L23: **MCP SuperAssistant G** is a community-enhanced Chrome extension (based on MCP SuperAssistant v0.7.3) that plugs a
> L27: 3. **Zero-build `.zip` install that works with any MCP server.** Extract the `.zip` and load it in Chrome with no G

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 1138
    line [129, 157, 210, 225, 309, 493, 617, 718, 760, 790, 817, 845, 892, 909, 945, 966, 981, 998, 1017, 1037, 1047]
```

2026-12-02 129 → 2026-12-24 1,047（+918）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ca928325d1b2` · [字段定义](../../DATASET.md)*
