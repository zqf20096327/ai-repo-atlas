# Dh-atomheart/assay

⭐ 90 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Dh-atomheart/assay) · [官网](https://dh-atomheart.github.io/assay/) · 个人维护 · 中文 README

**面向开发者的终端编码 agent：12 个工具读写执行代码**

在终端运行的编码 agent，核心是一个单循环：读取模型流式回复并执行工具调用，直至任务完成。12 个工具覆盖读、写、编辑、命令执行、检索与网络抓取；6 种权限模式控制写文件与命令执行授权；会话以带父节点 id 的 JSONL 树保存，支持恢复、分叉与无损压缩。零运行时依赖，Node 20+ 运行，支持 Linux/macOS/Windows，需配置提供商 API 密钥。当前版本 0.1.0，接口可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 个工具：Read、Write、Edit、Bash、Grep、Glob 等
- 6 种权限模式（default 到 bypass）控制写入与命令执行
- 会话以 JSONL 树保存，恢复/分叉/压缩共用一套机制
- 内置 32 家提供商、4 种协议适配器，支持本地推理后端

## 适用场景

- 让 agent 在终端里修改代码并运行测试
- 一次性解释或修复指定文件/模块的问题
- 通过权限模式在 CI/容器中安全运行 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: assay 是一个在终端里运行的编码 agent，支持 12 个工具和 6 种权限模式，零运行时依赖；会话记录以 JSONL 保存，可以直接用文本编辑器查看。
> L61: 内置 32 家提供商、4 种协议适配器。提供商包括 Anthropic、OpenAI、Google、xAI、Mistral、DeepSeek、Moonshot、智谱、MiniMax、DashScope、Ark 和 SiliconF

## 星数曲线

```mermaid
xychart-beta
    title "Dh-atomheart/assay 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 97
    line [12, 29, 51, 90, 90]
```

2026-12-26 12 → 2027-01-02 90（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `41bf4d77a701` · [字段定义](../../DATASET.md)*
