# yksanjo/deepseek-code

⭐ 20 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yksanjo/deepseek-code) · [官网](https://platform.deepseek.com/) · 个人维护

**终端 AI 编码助手 CLI，接入 DeepSeek API 读改代码**

运行在 DeepSeek API 上的终端编码代理：读取项目文件、搜索、编辑文件并执行 shell 命令，写操作和命令执行默认先征求用户确认，破坏性命令模式（如 rm -rf、sudo）在任何模式下被拦截。约 2,700 行 Python，MIT 许可，支持 --model 选择模型、DEEPSEEK.md 项目上下文注入、token 用量打印与 --max-turns 限制。要求 Python 3.10+，需自备 DeepSeek API key，费用按 token 计。目前为 Beta，未上架 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取/搜索/编辑/执行工具循环，写操作默认先确认
- 三级权限模式（默认/--trust/--yolo），破坏性命令始终拦截
- token 用量显示（含 DeepSeek context cache 计费部分）与输出截断控制成本
- DEEPSEEK.md 项目上下文文件，可 --no-context 关闭

## 适用场景

- 在终端里让代理定位并修复测试失败的代码
- 给现有代码批量补类型提示等小型任务
- 通过自定义 OpenAI 兼容端点接入其他模型服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A terminal coding agent that runs on the DeepSeek API. It reads your project, edits files and runs commands, asking 
> L20: Terminal coding agents are useful, and the bill adds up. deepseek-code gives you the same loop (read, search, edit,

## 星数曲线

```mermaid
xychart-beta
    title "yksanjo/deepseek-code 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8f4080789378` · [字段定义](../../DATASET.md)*
