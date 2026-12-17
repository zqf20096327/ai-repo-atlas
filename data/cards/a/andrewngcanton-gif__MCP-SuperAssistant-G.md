# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 909 · TypeScript · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**把 Gemini/AI Studio 网页订阅变成本地编码 agent 的 Chrome 扩展**

基于上游 MCP SuperAssistant v0.7.3 的社区增强版 Chrome 扩展：在 Gemini Web 与 Google AI Studio 页面注入 MCP 工具卡与自动多轮循环，将模型输出对接本地代理与 WebCodex 的 MCP 工具（读文件、搜代码、运行 shell 命令），实现读取→编辑→构建/测试→回传结果的免手抄工作流。内置 Compact 指令、RTK 输出压缩、并发/超60秒工具调用批量等待、历史回放拦截与中英双语 UI。提供免构建 .zip 安装包；本地 stdio 工具需另跑上游 Node.js 代理。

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

- 自动多轮工具循环：批量等待并发与 >60s 调用后合并回传
- WebCodex 集成，将本地项目文件夹暴露为 MCP 工具
- RTK 输出压缩与 Compact 指令降低上下文占用
- 免构建 .zip 安装，附 Windows/macOS/Linux 启动脚本

## 适用场景

- 用已有的 Gemini 订阅让网页端直接读写本地代码库
- 自动跑构建/测试并把结果回传给模型继续迭代
- 同时接多个本地 MCP 服务器做编码辅助

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **MCP SuperAssistant G** is a community-enhanced Chrome extension (based on MCP SuperAssistant v0.7.3) that plugs a
> L25: 3. **Zero-build `.zip` install that works with any MCP server.** Extract the `.zip` and load it in Chrome with no G

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 51 --> 987
    line [129, 157, 210, 225, 309, 493, 617, 718, 760, 790, 817, 845, 892, 909]
```

2026-12-02 129 → 2026-12-17 909（+780）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2f5c6f8421ad` · [字段定义](../../DATASET.md)*
