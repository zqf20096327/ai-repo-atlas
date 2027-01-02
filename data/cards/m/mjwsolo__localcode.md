# mjwsolo/localcode

⭐ 223 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mjwsolo/localcode) · [官网](https://mjwsolo.github.io/localcode/) · 个人维护

**在 Mac 上用本地模型执行 agentic 编码任务的 CLI**

LocalCode 是一个运行在 Apple Silicon Mac 上的 agentic 编码 CLI：读取/编辑项目文件、自主运行测试/构建/Git/shell 命令、按名称/内容/结构搜索代码、脚手架并启动应用，且项目外操作需确认。内置 15 个可选 GGUF 模型（从 Hugging Face 下载），按剩余内存推荐模型；在模型服务器之上加入投机草稿、KV 缓存量化、卡死检测等优化。可经 `localcode serve` 从手机/其他电脑访问，并作为 MCP 服务器被 Claude Code、Codex 等调用。要求 macOS 13+、16 GB 统一内存、Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个内置模型（多种尺寸）加 Hugging Face GGUF 搜索，按内存推荐
- 提供 OpenAI 兼容本地端点（localcode api）供其他应用调用
- 作为 MCP 服务器接入 Claude Code、Codex 等外部客户端
- 支持 Tailscale 远程配对，从手机浏览器使用

## 适用场景

- 在 Mac 本地离线运行 agentic 编码任务
- 把本地模型以 OpenAI 兼容端点暴露给其他本地应用
- 让 Claude Code/Codex 调用本地模型与文件操作能力
- 通过手机远程查看/控制家中 Mac 上的编码任务

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Agentic coding. Local models. On your Mac.
> L52: - Reads and edits files in your project
> L78: Choose from **15 models**, each in several sizes, for coding and image input. Models download from Hugging Face. Do

## 星数曲线

```mermaid
xychart-beta
    title "mjwsolo/localcode 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 218 --> 224
    line [219, 220, 221, 222, 223, 223]
```

2026-12-23 219 → 2027-01-02 223（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e32f363ffece` · [字段定义](../../DATASET.md)*
