# adirbenyossef/lovablood

⭐ 15 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/adirbenyossef/lovablood) · [官网](http://lovablood.dev/) · 个人维护

**本地运行的开源应用生成器：描述需求即产出可用 web 应用**

Lovablood 是一个在本地计算机上运行的应用构建工具：用户用自然语言描述应用，由接入的 AI 编码代理（Claude Code 等）生成代码，再经编译、测试、首屏控件按压测试与构建的验证流水线，失败则将错误回传给 AI 重试。应用以 Blood 语言编写并编译为原生程序与 WebAssembly，产物是普通 git 仓库，可脱离本工具运行。支持 MCP 服务器接入、GitHub 推送、Google Cloud Run 发布（标注尚未实测）。README 声明处于 pre-alpha 阶段，仅少数应用经真实模型构建验证，macOS Intel 无 Blood 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 生成结果须通过编译、应用自测、首屏控件测试与构建后计入
- 支持 Claude Code、Anthropic/OpenAI/Gemini/OpenRouter API key 或本地模型（须支持工具调用）
- 应用为普通 git 仓库，沙箱内编译测试且无网络与主目录访问
- 提供 MCP 接口，Claude Code、Cursor、Codex 等 MCP 客户端可操作它

## 适用场景

- 用自然语言生成小型 web 应用并在本地预览
- 在不上传代码到云端的前提下本地构建应用
- 通过自己的编码代理调用其 MCP 工具生成应用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Describe an app. Get one that works, built on your own computer with the AI you already have.
> L72: Every change goes through the compiler, the app's own tests, a test that presses every control on the first screen,
> L89: **Your AI.** Use what you already pay for, or a model on your own machine:

## 星数曲线

```mermaid
xychart-beta
    title "adirbenyossef/lovablood 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 15
    line [10, 14, 14]
```

2026-12-30 10 → 2027-01-02 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c647285400b3` · [字段定义](../../DATASET.md)*
