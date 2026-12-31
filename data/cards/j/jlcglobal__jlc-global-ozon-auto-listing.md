# jlcglobal/jlc-global-ozon-auto-listing

⭐ 146 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/jlcglobal/jlc-global-ozon-auto-listing) · [官网](https://jlcglobal.me) · 组织维护 · 中文 README

**俄语跨境电商卖家的 Ozon 自动上架与报错急救 CLI 工具**

面向俄罗斯跨境卖家的本地自动化流水线：从 1688 采集商品，经 15 步流程（类目匹配、变体规则、算价、俄语文案生成、图片生成与质检）最终构建并提交 Ozon 商品资料，支持多店铺隔离上传与 SQLite 状态记录。其中电商设计与图片生成两步委托给 Codex 执行的 skill。仓库另附带报错急救词典、佣金查询与税改测算等在线工具入口。社区版仅支持 OZON 单店本地流水线，多店矩阵与选品词库在云端工作台版本中提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 步本地流水线：从 1688 采集输入到 Ozon 上传提交
- 多店铺隔离上传，单店失败不阻塞其他店
- 电商设计与图片生成两步委托 Codex skill 执行
- 图片 QC 硬门槛与属性字段确定性编译

## 适用场景

- 把 1688 采集的商品自动处理成可提交 Ozon 的资料与图片包
- 多店铺批量上架时按店铺隔离提交并记录状态
- 查询 Ozon/WB/Yandex 高频上架报错的应对方法

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: AI Factory 是本地运行的 1688 → Ozon 自动上架生产线。当前目标不是 ERP，而是把工作室真实采集商品稳定处理成可提交 Ozon 的商品资料与图片包。
> L34: 真实执行顺序来自 `scripts/pipeline_runtime.py` 的 `PIPELINE_STEPS`（阶段 A 7 步 + 阶段 B 8 步，共 15 步）。除标注外，每步都是本地子进程或进程内函数，由 `scrip
> L8: > - 免费 AI 技能包与开源小工具：open-seller-skill/README.md（零依赖命令行查报错、算 2 件装抛重利润，Claude / Cursor / Codex 即装即用）

## 星数曲线

```mermaid
xychart-beta
    title "jlcglobal/jlc-global-ozon-auto-listing 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 138 --> 147
    line [139, 146]
```

2026-12-28 139 → 2026-12-31 146（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `682f56c9dc3b` · [字段定义](../../DATASET.md)*
