# AnayDhawan/oss-launch

⭐ 15 · Shell · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/AnayDhawan/oss-launch) · 个人维护

**让 Agent 扫描仓库并生成完整开源发布文件的 Claude 技能**

面向个人维护者的 Agent harness 技能：运行 /oss-launch 后扫描仓库的栈、已有文件、git remote 与密钥泄漏，仅就无法推断的内容提问，然后生成 README、LICENSE、CONTRIBUTING、SECURITY、CHANGELOG、issue/PR 模板与 CI 等 16 类文件，并附带 Show HN/Reddit/YouTube 发布 playbook。自带 audit.sh 评分与 apply.sh 无 Agent 的 headless 流程，可写入配置文件在纯 CI/终端运行；不覆盖已有文件，README 正文仅在 Agent 流程生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描-报告缺口-提问-生成的一体化流程（/oss-launch）
- audit.sh 对 16 类开源文件打分，apply.sh 提供 headless 模式
- 为 Codex CLI/Cursor/Gemini CLI/Windsurf/Aider 等构建可复制 bundle
- 不覆盖已有文件，跳过模板化 README 生成

## 适用场景

- 把只有代码和测试的个人项目补齐成规范的开源仓库
- 在 CI 中用 headless 模式批量生成开源文件并重新审计
- 发布开源项目时准备 Show HN/Reddit 的宣传素材

## 场景标签

 · 领域:开发者工具/开源项目脚手架

## 证据(README 行号)

> L9: **Take a repo open source the right way.** Run `/oss-launch` and it scans your repo, asks
> L40: This is a skill for agent harnesses. For Claude Code, install it where the harness discovers skills:
> L15: oss-launch in one line, then a real run: a sample project audits 4/16, one apply.sh writes 17 files, the same audit

## 星数曲线

```mermaid
xychart-beta
    title "AnayDhawan/oss-launch 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-01"]
    y-axis "stars" 14 --> 18
    line [17, 15, 15]
```

2026-12-03 17 → 2027-01-01 15（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `03e7708b81d0` · [字段定义](../../DATASET.md)*
