# Xavierhuang/quinny

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Xavierhuang/quinny) · [官网](https://lingcode.dev/quinny/) · 个人维护

**开发者 CLI：以验收测试核验 AI 生成代码并用本地模型修复**

Quinny 是一个开源 CLI，用于将可执行的验收规范（.qn 文件）编译成测试套件并在每次变更时运行，从而在 CI 中检查 AI 生成的代码是否满足验收标准；已保存的套件可离线验证，无需 API key。对未通过检查的独立 Python 文件，可调用本地 llama.cpp 模型生成修复候选并重跑套件供人工审阅。提供 scaffold/import/check/graph/plan 等子命令，测试套件支持 Python/JS/TS/Go/Swift。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .qn DSL 定义验收契约，测试结果与验收标准一一对应
- 保存的测试套件可离线复验，结果确定性可复现
- quinny repair 调用本地 llama.cpp 模型对 Python 文件做修复循环
- 测试套件输出支持 pytest/node:test/go test/swiftc 多语言

## 适用场景

- 在 CI 中用验收测试门禁检查 AI agent 产出的代码
- 对单测失败的 Python 文件用本地模型自动生成修复候选
- 把 Spec Kit 的 spec.md 转成可执行的验收契约

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Quinny is an open-source CLI for checking AI-generated code against your
> L31:  the code yourself, or use the local llama.cpp repair loop

## 星数曲线

```mermaid
xychart-beta
    title "Xavierhuang/quinny 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-23 13 → 2026-12-25 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2e72ea0d2c20` · [字段定义](../../DATASET.md)*
