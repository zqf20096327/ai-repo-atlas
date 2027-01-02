# arnx-dev/arnx

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/arnx-dev/arnx) · [官网](https://arnx.dev) · 组织维护

**为 coding agent 的改动生成可执行测试证据的代码审查 CLI**

arnx 是一个命令行工具：模型读取代码改动并列出可能被破坏的行为，为每个疑点生成测试，在 Docker 中分别在改动前后的代码上运行，只有三次都失败的测试才成为 finding，并附带第二意见复核机制。工作流包括 scan（快速列出疑点）、init/review（生成并运行测试）、triage/accept（人工判定并保留测试）、check（无模型参与跑已接受测试）。工具自身不修改用户代码。支持 Python、TypeScript/JavaScript、Rust 与 Go（后两者自称早期），浏览器端测试不运行，单次 review 限 200 KB 改动。无模型 key 时可经 arnx cloud 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 改动前后对照运行测试，输出 regression/already broken/changed 等判定
- 每个 finding 必须对应一个三次运行均失败的测试
- 第二意见复核机制，被质疑的 finding 保留并标记 disputed
- 接受后的测试沉淀到 .arnx/tests/ 供 arnx check 复跑

## 适用场景

- coding agent 提交改动后验证是否引入回归
- 为改动生成可长期守护行为的回归测试
- 在不共享私密文件的前提下让模型分析改动

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Your coding agent says the change is done. arnx tests whether it is.
> L6: runs it in Docker on your code with the change and without it. Every finding is a test that failed.
> L55:  1. SET UP A Docker image that can run your tests, and throwaway copies of your code

## 星数曲线

```mermaid
xychart-beta
    title "arnx-dev/arnx 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-24", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 15, 15]
```

2026-12-04 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c9511b2824e7` · [字段定义](../../DATASET.md)*
