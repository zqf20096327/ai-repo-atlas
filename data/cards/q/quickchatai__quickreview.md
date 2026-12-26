# quickchatai/quickreview

⭐ 10 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/quickchatai/quickreview) · [官网](https://www.npmjs.com/package/@quickchatai/quickreview) · 组织维护

**AI 代码审查工具：审查 coding agent、终端与 GitHub PR 的代码变更**

通过约十几个 lens（各查一类问题的窄域审查器）读取变更，lens 选取由无模型介入的规则决定，各 lens 以只读工具并行审查 diff，去重后由 validator 对照代码复核，最终合成一份含 severity/confidence/lens 来源的审查报告。支持 Claude Code/Codex/Copilot CLI/Cursor 插件、终端 CLI 及常驻 PR 机器人三种运行方式，底层运行在开源 coding agent pi 上，需单独登录模型 provider。默认 dry_run，不向 GitHub 发布；作者声明处于 beta。自带 185 个真实 PR 的基准数据集并公开在 Hugging Face。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- lens 并行审查 + validator 对照代码复核的多阶段流水线
- 支持安装为 Claude Code/Codex/Copilot CLI/Cursor 等编码代理的插件
- 可作终端 CLI（qcr）或常驻 PR 机器人运行，机器人路由需 Docker
- 执行边界：只读代码，不运行仓库内任何构建/测试/脚本

## 适用场景

- 在 PR 合并前由 AI 审查找出高危缺陷
- 在编码代理内对本分支或未提交变更发起审查
- 在自己服务器上常驻运行，自动审查仓库的 pull request

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  An open-source AI code reviewer for your coding agent, your terminal and your pull requests.
> L17: QuickReview reads a change through a dozen or so *lenses*, picked for the
> L59: - **You sign in to a model provider, separately.** QuickReview runs on

## 星数曲线

```mermaid
xychart-beta
    title "quickchatai/quickreview 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d73fac19c693` · [字段定义](../../DATASET.md)*
