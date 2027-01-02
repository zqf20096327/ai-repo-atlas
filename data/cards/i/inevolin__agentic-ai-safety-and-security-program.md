# inevolin/agentic-ai-safety-and-security-program

⭐ 14 · TypeScript · 推送 2026-11-16 · [GitHub](https://github.com/inevolin/agentic-ai-safety-and-security-program) · [官网](https://inevolin.github.io/agentic-ai-safety-and-security-program/) · 个人维护

**面向部署 Agent 的企业：Agent 红队攻击研究与防御培训平台**

在 Anthropic 黑客松期间完成的研究项目：构建 24 个间接提示注入攻击端到端测试生产 Claude 模型（Haiku/Sonnet/Opus），产出三件交付物——可复现的红队 CTF harness（26 个企业场景攻击 demo，各一个 shell 脚本）、1,054 行防御 playbook（10 个防御原语、17 张攻击剖析卡）、以及 Next.js 14 培训平台（六模块课程、测验、40 题监考考试、签名 PDF 证书）。底层语料为 1,205 条跨 10 个攻击分类的索引来源；GitHub Pages 静态导出版暂停了考试与发证功能，本地运行需 pnpm 安装 web/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个间接提示注入攻击针对生产 Claude API 测试，单脚本可复现
- 1,054 行防御 playbook：10 个防御原语 + 17 张攻击剖析卡
- 六模块培训平台，含测验、40 题监考考试与可公开验证的签名证书
- 1,205 条索引来源跨 10 个攻击分类学

## 适用场景

- 安全团队为部署 Agent 的组织制定防御策略与检测信号
- IT 管理员与开发者通过课程学习 Agent 数据投毒等攻击面
- 红队/蓝队复现攻击 demo 验证自家模型表现

## 场景标签

`网络安全` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L34: The corpus underneath all of it: **1,205 indexed sources** across ten attack taxonomies — every major paper, blog, 
> L126: |**`attacks/`**|Red-team CTF harness running documented attack vectors against `claude -p` (Haiku / Sonnet / Opus)

## 星数曲线

```mermaid
xychart-beta
    title "inevolin/agentic-ai-safety-and-security-program 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `42367385ff98` · [字段定义](../../DATASET.md)*
