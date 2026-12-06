# Fabian-Galvez/DensePack

⭐ 44 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/Fabian-Galvez/DensePack) · [官网](https://fabian-galvez.github.io/DensePack/) · 个人维护

**把文本打包成图像供 Claude Code 读取以降低 token 成本的插件**

DensePack 将 agent 需要读取的文件与 Bash 输出渲染为 PNG 图像（含 .doc/.docx），利用图像按 28×28 像素计费的机制，使同一段文本约占一半 token；原文精确副本保存在本地 `.claude/densepack-vault`，配合误读防护（短文件回退文本、Edit 前校验、易错行以文本附带）。以 Claude Code / Cowork 插件形式提供，附右键工具与 HTML 应用；README 给出 Opus 5.5 会话成本基准数据。中日韩等字体缺失超 2% 的文件保持文本，Haiku 收文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件与 Bash 输出打包为图像，图像 token 约为原文本一半
- 提供 10 个斜杠命令控制打包行为（/maxpack、/densetext、/bakpack 等）
- 误读防护：Edit 前校验、精确文本本地副本、易错行以文本附带
- 跨 Windows/Linux/macOS 运行，缺 Python 时自动下载安装

## 适用场景

- 长会话中让 Claude Code 读取大量代码文件时降低 API 成本
- 编写架构文档或代码追踪等需读取数千行代码的任务
- 在 Pro/Max 订阅限额内用同样额度完成更多读取工作

## 场景标签

 · 领域:LLM 基础设施/开发效率工具

## 证据(README 行号)

> L65: DensePack works in Claude Code and in Cowork. INSTALL.md has the steps for both, on Windows, macOS and Linux.
> L78: DensePack saves by packing what the agent reads and the output of its commands into images. The files that the agen

## 星数曲线

```mermaid
xychart-beta
    title "Fabian-Galvez/DensePack 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-12-03", "2026-12-06"]
    y-axis "stars" 31 --> 45
    line [32, 38, 39, 43, 44, 44]
```

2026-11-06 32 → 2026-12-06 44（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `db045f36be04` · [字段定义](../../DATASET.md)*
