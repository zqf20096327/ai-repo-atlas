# ianewsfr-a11y/masthead

⭐ 4 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/ianewsfr-a11y/masthead) · 个人维护 · 中文 README

**本地 Web 控制台：可视化管理 Horizon AI 新闻雷达的运行**

为开源项目 Horizon（AI 新闻雷达）提供的本地 Web 控制台，由第三方 Ergonia 发布。功能包括：按主题组织域（每个域独立配置、数据与运行记录）、分阶段运行流水线（收集/评分/筛选/写作/简报）、运行检查器展示每条新闻的得分与保留或丢弃原因、零成本重放（调整最低分数且不调用模型）、Markdown 简报按语言查看。以 Python 包安装，服务器仅监听 loopback 地址，密钥保存在本地文件。自述为早期原型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 运行检查器：逐条展示得分、模型理由与保留/合并/丢弃环节
- 零成本重放：调整最低分数即可预览结果，不调用模型
- 域编辑器一步一屏：主题与 AI、来源、编辑规则、设置、试运行
- 本地运行：服务器仅监听 127.0.0.1，密钥存于本地 env 文件

## 适用场景

- 分阶段调试 Horizon 新闻收集流水线的来源与配置
- 查看每次运行中每条新闻被保留或过滤的原因
- 为不同主题创建并管理多个 Horizon 域与预设来源列表
- 导入已有的 Horizon 配置继续使用

## 场景标签

 · 领域:新闻聚合/开发运维工具

## 证据(README 行号)

> L3: A local web console for Horizon, the open-source AI news radar. Published by Ergonia, under the MIT licence. MastHea
> L21: - **Domain editor.** Create a domain or change one in the same screen: subject and AI, sources (paste, test, add), 
> L99: Horizon is a dependency, pinned to one commit. MastHead calls the pipeline service Horizon ships for assistants (`s

## 星数曲线

```mermaid
xychart-beta
    title "ianewsfr-a11y/masthead 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `71a336d3fc92` · [字段定义](../../DATASET.md)*
