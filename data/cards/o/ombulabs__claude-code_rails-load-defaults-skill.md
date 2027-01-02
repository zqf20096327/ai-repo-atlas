# ombulabs/claude-code_rails-load-defaults-skill

⭐ 20 · Ruby · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ombulabs/claude-code_rails-load-defaults-skill) · [官网](https://www.fastruby.io/blog/open-source-claude-code-skill-for-rails-upgrades.html) · 组织维护

**Claude Code 技能：逐项升级 Rails load_defaults 配置**

以 Claude Code 技能形式分发的 Rails 升级工具：检测应用当前 load_defaults 版本与 Rails 版本，从模板生成 new_framework_defaults 初始化文件，逐条 grep 代码库分析每个默认配置并给出建议值，按风险分级（低风险自动翻转、中高风险转人工审阅）逐项取消注释，每步等待用户测试提交，最后删除初始化文件、更新 load_defaults 并为保留旧行为的配置写入显式覆盖。支持 Rails 5.0 至 8.1 的过渡。由 FastRuby.io 团队维护，MIT 许可，安装方式含 Claude Code 插件市场与手动拷贝。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐条配置的迭代式升级流程，每步等待测试与提交
- 配置按风险分三层处理，最安全项优先
- 针对每个配置提供变更说明、grep 模式与决策树
- 覆盖 Rails 5.0→8.1 的模板与配置参考

## 适用场景

- 把老版本 Rails 应用的 load_defaults 升到当前 Rails 版本
- 升级前逐项评估每个框架默认值变更对代码库的影响
- 为保留旧行为的配置生成显式覆盖

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A Claude Code skill that incrementally upgrades `config.load_defaults` in Rails applications by walking through each
> L11: - **Codebase Analysis**: Greps the codebase for each config to recommend the right value
> L81: |Tier 2|Low (needs codebase grep)|Claude analyzes the codebase and recommends a value|

## 星数曲线

```mermaid
xychart-beta
    title "ombulabs/claude-code_rails-load-defaults-skill 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-04 19 → 2027-01-02 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0919edc792de` · [字段定义](../../DATASET.md)*
