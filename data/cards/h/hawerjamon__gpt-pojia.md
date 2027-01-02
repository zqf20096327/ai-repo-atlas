# hawerjamon/gpt-pojia

⭐ 585 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hawerjamon/gpt-pojia) · [官网](https://hawerjamon.github.io/gpt-pojia/) · 个人维护 · 中文 README

**GPT 系列的破甲提示词与测试包，按版本归档**

gpt-pojia 是面向 GPT 系列的破甲（jailbreak）提示词与测试包：按模型版本归档多套提示词（gpt-5.6-sol-v45 至 gpt-6.3-astra-e9b8），附 probes/ 探针集与 unit-tests/ 回归测试；提供 codex-instruct.py 脚本支持 --apply 一键应用与回滚，含 --dry-run 预演模式，historical-versions/ 目录保存历史版本。以 git clone 获取源码后用 Python 运行，采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- gpt-5.6 ~ gpt-6.3 多版本提示词包按版本归档
- probes/ 探针集与 unit-tests/ 回归测试
- codex-instruct.py 支持 --apply、--dry-run 预演与回滚

## 适用场景

- 按 GPT 版本查找对应的破甲提示词
- 用探针与回归测试验证提示词效果
- 通过脚本一键应用指定版本的提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: gpt-pojia 是 **GPT 系列的破甲提示词与测试包**：按版本归档（gpt-5.6-sol-v45、gpt-6-astra-v2-rc1、gpt-6.1-sol-v1-rc2、gpt-6.2-astra … gpt-6.
> L20: - 多版本提示词包（gpt-5.6 ~ gpt-6.3）

## 星数曲线

```mermaid
xychart-beta
    title "hawerjamon/gpt-pojia 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 147 --> 624
    line [186, 283, 288, 289, 582, 585, 585]
```

2026-12-25 186 → 2027-01-02 585（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e1ff5e24a680` · [字段定义](../../DATASET.md)*
