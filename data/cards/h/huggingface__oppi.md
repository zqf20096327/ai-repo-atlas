# huggingface/oppi

⭐ 253 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/oppi) · 组织维护

**基于 Pi 1.2.0 并按排行榜发现优化工具与提示词的 agent 运行器**

oppi 在 Pi 1.2.0 之上加一个扩展（extension/oppi.ts），替换其四个工具与系统提示词，改动均来自 Harness Leaderboard 轨迹分析得出的发现：超时改为仅终止前台进程以保留后台服务器、命令默认 300 秒超时、输出截断保留头 1/3 与尾 2/3、 进度条帧压缩、图片标注文件名、编辑后返回带行号 diff、接受参数别名、降低每次调用的提示词开销等。模型、压缩、reasoning replay、会话与 JSON 输出沿用 Pi，可作 Pi 包加载或经 Harbor/HLB 接入评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Pi 1.2.0 的同一 lockfile 安装，仅替换工具与系统提示词
- 超时仅终止前台进程、保留后台服务器（SIGINT→SIGKILL 策略）
- 默认 300 秒命令超时与 12,000 字符头部/尾部保留截断，可经 OPPI_BASH_TIMEOUT 等环境变量配置
- 支持作为 Pi 包加载、Harbor 适配器及 Harness Leaderboard 补丁三种接入方式

## 适用场景

- 为 agent 基准评测提供经过排行榜结果改进的 harness 配置
- 在现有 Pi 安装上以扩展形式替换工具与提示词
- 在长时任务中运行后台服务并避免超时被误杀

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: oppi is Pi 1.2.0 plus one Pi extension (`extension/oppi.ts`). The extension
> L10: already among the cheapest harnesses and replays reasoning, so oppi starts from it and changes only the tools
> L38: bin/oppi --print "fix the failing test"         # any pi flag works; it is pi --extension extension/oppi.ts

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/oppi 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 139 --> 263
    line [149, 178, 193, 219, 253]
```

2026-12-19 149 → 2026-12-23 253（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4a9e413f692a` · [字段定义](../../DATASET.md)*
