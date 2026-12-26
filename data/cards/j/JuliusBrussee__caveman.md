# JuliusBrussee/caveman

⭐ 128,732 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/JuliusBrussee/caveman) · [官网](https://docs.caveman.so/caveman) · 个人维护

**让编码 agent 少说少读以省 token 的技能+本地代理**

由技能（slash 命令）与本地代理组成的工具，作用于 Claude Code、Codex、Gemini CLI 等 30+ 编码 agent："Say less" 以固定规则压缩回答（代码/命令/错误信息逐字保留，提示词不改动）；"Read less"（trim-2，内置 3.6MB 本地模型）在模型读取前裁剪工具输出，并折叠旧输出与重复行；另有 Auto 选模型、Blocks 复用脚本、Browse 压缩网页等模块，每个模块可单独开关。所有裁剪结果先存本地磁盘、原始内容可恢复。通过 npx 一条命令安装，需 Node.js 22.13+，在本机用用户已有订阅和密钥运行。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 51,90 位贡献者
- 涨星:近 1 天 **+418**(自 20261016 起算)
- 安装:npm 包 `@caveman-ai/cli@latest` 月下载无数据
- 平台:WINDOWS / LINUX · 协议:MCP

## 能力要点

- Say less：结构化短回答规则，代码/路径/错误逐字保留，提示词不重写
- Read less：trim-2 本地模型按问题裁剪工具输出，原始内容可恢复
- 一个 npx 命令同时作用于 30+ 编码 agent，各模块可单独开关
- 自带多组基准数据并公开第三方复现（Adobe/JetBrains/Elastic）

## 适用场景

- 降低编码 agent 的会话 token 成本
- 压缩日志/测试/JSON 等大体积工具输出
- 为多个编码 agent 统一套用简短输出风格

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L62: After that, plain `claude` stays caveman'd. So do Codex, Gemini CLI, OpenCode, and 30+ more. It runs on your machin
> L184: |**trim-2**|A 3.6 MB local model inside caveman reads your ask and keeps only the lines of each tool result that a

## 星数曲线

```mermaid
xychart-beta
    title "JuliusBrussee/caveman 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 122511 --> 129297
    line [123076, 123311, 123493, 123696, 124028, 124358, 124630, 124894, 125065, 125243, 125462, 125869, 126091, 126254, 126426, 126611, 126834, 126952, 127252, 127472, 127623, 127821, 128054, 128242, 128429, 128593, 128732]
```

2026-11-27 123,076 → 2026-12-26 128,732（+5,656）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4b2159da0bce` · [字段定义](../../DATASET.md)*
