# monikalnbo/awesome-blood

⭐ 13 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/monikalnbo/awesome-blood) · 个人维护 · 中文 README

**Blood 语言生态的机器可读编目索引（4452 条），供 AI agent 检索**

对 Blood 语言生态的全网编目：收录 4452 条官方包、社区库、工具、应用、游戏、学习资源与文章，按仓库去重并记录来源。数据以 index.yaml（YAML）提供机器可读版本，供 agent 与 blood-pip 消费；每日由 GitHub Actions 定时同步注册表、GitHub topic 与社区清单，重验 star 数并按版本字段分类。另有 CI 用 blood check 对 250 个仓库上限的子集做编译兼容性测量，结果记入 compat.yaml。注意 Blood 语言本身处于 pre-alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4452 条去重条目，附带记录来源的 index.yaml 机器可读索引
- 每日自动同步（每日两次 Asia/Shanghai 08:00/18:00）并重验 star 数
- 每条目按 package.blood 显式声明的 blood_versions 分类，未声明记为 unknown
- CI 对上限 250 个仓库做 blood check 编译验证，裁决写入 compat.yaml

## 适用场景

- 为编写 Blood 代码的 AI agent 提供可检索的生态包索引
- 按 Blood 版本筛选兼容的社区库
- 本地快速查询特定类别或作者的生态项目

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L13: The whole-web index of the Blood
> L16: for the language AI agents write. Machine-readable version:

## 星数曲线

```mermaid
xychart-beta
    title "monikalnbo/awesome-blood 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 14
    line [9, 11, 13, 13]
```

2026-12-30 9 → 2027-01-02 13（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `8dacaece5efd` · [字段定义](../../DATASET.md)*
