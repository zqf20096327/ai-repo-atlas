# 0xchamin/hummcode

⭐ 10 · Python · MIT · 推送 2026-05-20 · [GitHub](https://github.com/0xchamin/hummcode) · [官网](https://pypi.org/project/hummcode/) · 个人维护

**极简模型无关的终端 AI 编码 agent，供开发者读写文件与执行命令**

基于 LiteLLM 的 Python 编码 agent，以 `while True` 循环加少量原语工具（read_file/list_files/edit_file/execute_bash/oracle）构成核心。机制包括：树状会话记忆（节点含 parent_id，支持 rewind、分支与超限时 compact 摘要压缩）、搜索替换式外科编辑、文件与 shell 操作前的权限门控（y/n/all）、oracle 模式将独立子问题委托给廉价次级模型、全量 token/成本/延迟追踪至 Langfuse。提供 Textual 双窗格 TUI 与 headless CLI 两种界面，模型可通过环境变量或 /model 命令切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 树状会话记忆：rewind、分支探索与 compact 摘要防 token 溢出
- LiteLLM 统一接口，改一个环境变量即可切换 100+ 供应商的模型
- 文件编辑与 bash 执行前的权限门控（PermissionManager）
- Oracle 模式将孤立子问题委托给次级廉价模型以节省主上下文

## 适用场景

- 在终端中让 agent 读取代码库并按批准逐步修改文件
- 通过 oracle 把文档摘要等孤立查询交给便宜模型处理
- 需要可审计、可回溯会话历史的编码 agent 使用方式

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: `hummcode` is an open-source AI coding agent built from first principles. No framework magic. No black boxes. Just 
> L27: |**Model agnostic**|LiteLLM under the hood. Swap Claude, GPT-4o, Mistral, or Ollama by changing one env variable.|
> L35: Traditional coding agents run a single LLM call and hope for the best. `hummcode` runs a structured agent loop:

## 星数曲线

```mermaid
xychart-beta
    title "0xchamin/hummcode 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6acff43dd3cc` · [字段定义](../../DATASET.md)*
