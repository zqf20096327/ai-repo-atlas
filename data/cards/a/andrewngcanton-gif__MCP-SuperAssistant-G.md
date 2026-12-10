# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 718 · TypeScript · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**把 Gemini 网页版/AI Studio 接到本地 MCP 工具的 Chrome 扩展**

基于原版 MCP SuperAssistant v0.7.3 的社区增强 Chrome 扩展，在 Gemini 网页版与 Google AI Studio 页面注入 MCP 侧栏，将模型输出转为工具调用并自动回传结果，形成读码/改文件/跑构建测试的多轮闭环。复用已有网页订阅额度，不经 API 计费。通过 SSE 连接本地 Proxy 汇聚 stdio 服务器，深度适配 WebCodex 提供文件读写与终端命令工具；含 Compact 精简指令、RTK 输出压缩、中英双语界面。仅支持 Windows 与 macOS Chrome，不支持 Linux 与 Firefox。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免构建 .zip 加载，兼容标准 MCP 服务器与 WebCodex
- 多工具并发合批与自动发送，含 60 秒以上慢工具等待
- Compact 精简工具说明与可选 RTK 冗长输出压缩
- 工具报错与裸 JSON 简写块的自动补发完整指令自愈机制

## 适用场景

- 用已有 Gemini 网页订阅驱动本地项目的读写与命令执行
- 在 AI Studio 页面里跑多轮自动工具调用闭环
- 通过 WebCodex 让网页模型像本地编程助手一样操作代码目录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  把 Google AI Studio 与 Gemini 网页版订阅变成一个免 API 账单焦虑的本地 AI 编程助手——自动完成「多轮读码 / 搜码 → 改文件 → 跑构建与测试 → 回传结果」的完整闭环。
> L21: **MCP SuperAssistant G** 是一款社区增强版 Chrome 扩展（基于 原版 MCP SuperAssistant v0.7.3），把已有的大模型订阅直接接到本地项目上。三条核心价值：
> L25: 3. **零构建 `.zip` 安装，兼容任意 MCP 服务器。** 解压 `.zip` 后在 Chrome 直接加载，无需 Git 或 pnpm 源码构建；内置 Windows / macOS 一键启动脚本打通 WebCodex

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 71 --> 776
    line [129, 157, 210, 225, 309, 493, 617, 718]
```

2026-12-02 129 → 2026-12-10 718（+589）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `8fa4c338d38a` · [字段定义](../../DATASET.md)*
