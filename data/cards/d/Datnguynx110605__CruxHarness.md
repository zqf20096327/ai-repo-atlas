# Datnguynx110605/CruxHarness

⭐ 3 · Shell · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Datnguynx110605/CruxHarness) · 个人维护

**Mac 终端 AI 结对编程 CLI：先询问、用你的检查证明完成**

面向 macOS（14+，Apple silicon）的终端 AI 结对编程工具：模型不直接操作用户机器，由普通代码决定命令运行、询问或拒绝，命令在无网络的 macOS 沙箱中执行。核心机制包括：以用户自定义的 build/test/lint 通过与否判定完成、/undo 撤销编辑并检测文件冲突、/pipeline 分计划-构建-评审三段并可在各段指定不同模型、auto mode 由独立模型调用预批普通命令。安装脚本免费，密钥存于 macOS Keychain，由用户自选模型并直接向提供商付费。闭源，仓库仅含安装器、文档与发行版，不接受代码贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令经普通代码裁决并在 macOS 沙箱运行，默认无互联网
- 以用户自己的 ruff/pytest 等检查输出 Checked and passing 判定
- /pipeline 三段流水线（计划/构建/评审），重要发现回送修复
- 支持 Claude、OpenAI、Gemini 或自服务器模型，/model 随时切换

## 适用场景

- 在 Mac 终端按自己的测试标准验证 AI 改动
- 限制 AI 对敏感文件、联网与删除操作的权限
- 用多模型流水线对 AI 产出做独立评审

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: Crux, with a blue pixel bear. Asks first. Proves its work. AI pair programming in your Mac terminal. Beside it, a sh
> L27: The model never touches your Mac directly. It asks, and ordinary code decides what happens next. Commands run in a 
> L53: Use Claude, OpenAI, Gemini or a model on your own server, and switch any time with `/model`. Models and pipeline

## 星数曲线

```mermaid
xychart-beta
    title "Datnguynx110605/CruxHarness 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5c6555e6e059` · [字段定义](../../DATASET.md)*
