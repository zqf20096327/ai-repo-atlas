# ngtiendong/Deskcheck

⭐ 10 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ngtiendong/Deskcheck) · [官网](https://ngtiendong.github.io/Deskcheck/) · 个人维护 · 中文 README

**投稿前 LaTeX 论文桌拒问题检查的命令行工具**

面向 ICML 2027 与 ACL ARR 投稿者的本地命令行检查器：从编译 PDF 统计正文页数、检查必需章节、匿名性泄露（PDF 元数据/邮箱/致谢等）、针对 LLM 审稿人的隐藏文本与提示注入，并逐一在 Crossref、OpenAlex、arXiv、DataCite、DBLP 核验引用与 DOI 指向。默认本地优先，`--offline` 不发送任何数据；输出 text/json/github/sarif 格式，退出码适配 CI 与 pre-commit。通过 uvx/pipx 运行，另提供 Claude Code 插件与 GitHub Action。作者声明非任何会议官方工具，检查通过不构成保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检查页数、必需章节、匿名泄露、隐藏文本与提示注入、无法核验或 DOI 错配的引用
- 引用逐条查询 Crossref/OpenAlex/arXiv/DataCite/DBLP，支持 --offline 全离线
- 自动从样式文件识别会议，支持自定义 venue YAML
- 输出 SARIF/GitHub Actions 格式，退出码支持 CI 与 pre-commit 集成

## 适用场景

- ICML/ACL 投稿前自查页数与必需章节是否遗漏
- 排查论文中的匿名性泄露与作者信息
- 核验参考文献是否存在、DOI 是否指向正确论文
- 在 GitHub Actions 中对同步的 Overleaf 项目自动检查

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **deskcheck is a command-line checker for LaTeX papers. It finds desk-reject problems before you submit to
> L32: |`hidden`|White / tiny / transparent text and prompt injection aimed at LLM reviewers, in the LaTeX source|

## 星数曲线

```mermaid
xychart-beta
    title "ngtiendong/Deskcheck 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 6 --> 11
    line [7, 10, 10]
```

2026-12-25 7 → 2027-01-01 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5740d6ee3d08` · [字段定义](../../DATASET.md)*
