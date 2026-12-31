# FabioFiorita/porcelain

⭐ 16 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/FabioFiorita/porcelain) · [官网](https://porcelain.fabiofiorita.com) · 个人维护

**由新 agent 逐行走读代码变更的开发者代码评审工具**

Porcelain 将编码 agent 完成的变更交给一个未接触过该工作的 agent，由其读取并生成逐步的 Walkthrough：说明改了什么、为何改动，并在代码旁留下需要用户决策的问题；用户提问后可将答案并入评审草稿，手动发布为 pull request 评论或 Markdown。它本身不运行编码 agent，而是配合已有的 agent 使用；走读 agent 只读运行、不编辑代码。提供 Mac 应用、浏览器/服务器模式及移动端，无账号、代码留在本机，走读通过用户自己的 Claude Code 或 Codex 登录生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 新 agent 生成逐步 Walkthrough，代码行旁附注释与待决策项
- 读步骤即标记文件已评审，未覆盖文件在末尾列出
- 走读 agent 只读运行，不编辑代码、不伪造证据
- 支持 Mac 应用、浏览器/服务器与 iOS/Android 客户端

## 适用场景

- 评审自己未曾逐行阅读的 agent 生成代码
- 在代码旁就架构与产品决策向 agent 提问
- 将评审结果发布为 pull request 评论或交给编码 agent 的 Markdown

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Porcelain hands a change to an agent that has never seen it. That agent reads the work and writes a **Walkthrough**:
> L17: Porcelain does not run your coding agent. It sits beside the one you already use, in the terminal, the desktop app 
> L54: Porcelain writes walkthroughs through the Claude Code (`claude`) or Codex (`codex`) CLI on the machine that runs th

## 星数曲线

```mermaid
xychart-beta
    title "FabioFiorita/porcelain 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-16", "2026-12-31"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-02 14 → 2026-12-31 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f89d66075491` · [字段定义](../../DATASET.md)*
