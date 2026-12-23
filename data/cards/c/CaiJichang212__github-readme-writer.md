# CaiJichang212/github-readme-writer

⭐ 3 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/CaiJichang212/github-readme-writer) · 个人维护 · 中文 README

**为 Antigravity 插件生态生成开源仓库双语 README 与发布门禁**

面向 Antigravity 的开源项目文档插件，以 4 回合工作流完成仓库盘点、SPDX 协议生成、中英双语 README 编写、本地校验与发布。提供 8 个 CLI 子命令：inspect 盘点 git 仓库信息，fetch-license 从 7 份内置离线 SPDX 包生成 LICENSE，fix-anchors 修复 U+FE0F 锚点断链，lint 做确定性校验，verify-local 聚合 lint/测试/提交，publish 原子建仓推送并经 GitHub HTML 渲染 API 验证线上锚点。纯 Python 标准库实现，零第三方依赖，需 Python 3.10+，远端功能依赖 gh CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 回合工作流：盘点→双语编写→门禁→原子发布
- 7 份官方 SPDX 协议离线包，自动替换年份与版权人
- 确定性修复复合 Emoji U+FE0F/U+200D 锚点断链
- 调用 GitHub 渲染 API 实测线上锚点命中率

## 适用场景

- 为新开源仓库一键生成中英双语 README 与 LICENSE
- 批量修复 README 中 GitHub 渲染断链的锚点
- 发布前聚合运行 lint、单元测试与提交门禁

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L26: > **一句话定位**：指向任意本地开源仓库，在 **4 个回合、0–1 次提权审批**内全自动完成**单命令代码事实盘点 + 离线官方 SPDX `LICENSE` 自动填年份/作者 → 中英双语高转化 README 编写 → 
> L96: |`lint`|本地确定性校验：锚点、`U+FE0F`、相对死链、Mermaid、Badge/版本、双语互链、保留块|`0` 通过 / `1` 缺陷|

## 星数曲线

```mermaid
xychart-beta
    title "CaiJichang212/github-readme-writer 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `68fa7cc0c0ef` · [字段定义](../../DATASET.md)*
