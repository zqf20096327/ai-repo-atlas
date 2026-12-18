# turri-oss/turri-cli

⭐ 59 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/turri-oss/turri-cli) · [官网](https://turri.dev) · 组织维护

**面向开发者的再生软件 coding agent CLI：维护系统定义而非代码**

基于 pi 构建的 CLI coding agent，主张维护系统定义（specs、tests、ADR，以 ***plain 格式存储）而非维护代码：描述意图后生成代码，需求变化时从定义重新生成受影响代码而非增量补丁，并用独立测试验证实现符合定义。支持采集现有代码库为 ***plain（/capture）、双模型分工（harness/coding/judge）、Docker 运行及配套桌面应用。需要 Git、Bash、Node.js 22.19+，运行于 macOS/Linux/WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 ***plain 系统定义再生成代码，drift 工具度量代码偏移
- harness/coding/judge 三模型分工，可按角色配置模型
- /capture 将现有代码库蒸馏为 ***plain，--in-place 直接再生成
- 独立测试验证生成实现，agent 无法修改测试

## 适用场景

- 用自然语言描述需求并生成可审查的系统定义与代码
- 将现有代码库捕获为系统定义后按需再生成
- 以可审查的定义替代逐 prompt 补丁的维护方式

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **turri** is the first coding agent with the power of regenerative software. It gives you back control over engineer
> L172: `turri login`'s models are only a starting point. **turri** is built on pi, so any model pi supports works - Anthr

## 星数曲线

```mermaid
xychart-beta
    title "turri-oss/turri-cli 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-18"]
    y-axis "stars" 51 --> 60
    line [52, 56, 59, 59]
```

2026-12-02 52 → 2026-12-18 59（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e92030424bda` · [字段定义](../../DATASET.md)*
