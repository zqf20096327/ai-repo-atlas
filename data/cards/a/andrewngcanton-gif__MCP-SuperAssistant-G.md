# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 892 · TypeScript · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**把 Gemini 网页版与 AI Studio 接到本地 MCP 工具的 Chrome 扩展**

基于原版 MCP SuperAssistant v0.7.3 的社区增强分支 Chrome 扩展：在 Gemini 网页版与 Google AI Studio 页面注入侧栏，通过本地 Proxy（SSE）连接 MCP 服务器与 WebCodex，使网页端模型能读写本地项目文件、执行终端命令，并支持多轮工具调用自动合批与自动发送。提供 Compact 精简工具说明、RTK 输出压缩开关、双语界面与跨平台预构建 .zip 免构建安装；复用已有订阅额度，无需另行购买 API。暂不支持 Firefox。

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

- 通过本地 Proxy 将 SSE 桥接到 WebCodex / 标准 MCP 服务器
- 多工具并发合批、超 60 秒慢调用等待与自动发送闭环
- Compact 精简工具说明与可选 RTK 终端输出压缩
- Windows/macOS/Linux 预构建 .zip 免源码编译加载

## 适用场景

- 让 Gemini 网页版订阅直接读写和修改本地代码项目
- 在 AI Studio 中自动完成读码改码跑测试的多轮闭环
- 压缩高噪声命令输出以节省上下文占用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **MCP SuperAssistant G** 是一款社区增强版 Chrome 扩展（基于 原版 MCP SuperAssistant v0.7.3），把已有的大模型订阅直接接到本地项目上。三条核心价值：
> L59: 如果已经有扩展可访问的 MCP 服务地址，直接在侧栏配置相应的连接类型和地址。有本地 `stdio` 工具，或希望把多个服务汇总成一个地址时，可以使用原版 MCP SuperAssistant Proxy。
> L74: WebCodex（Windows 实测 v0.5.0 并兼容 v0.5.1，macOS 与 Ubuntu 24.04 x86_64 实测 v0.5.1）可以把本机代码目录封装为「读文件 / 搜代码 / 执行终端命令」等 MCP 工

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 53 --> 968
    line [129, 157, 210, 225, 309, 493, 617, 718, 760, 790, 817, 845, 892]
```

2026-12-02 129 → 2026-12-16 892（+763）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `b3b4d81b7713` · [字段定义](../../DATASET.md)*
