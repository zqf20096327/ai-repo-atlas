# drobins25/craft

⭐ 74 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：以产品视角提问并规划、构建、测试功能**

Craft 是一个以 Claude Code 插件形式分发的开发工作流工具，围绕三个命令（/craft:annotate、/craft:mockup、/craft:dial）组织：在浏览器打开的页面上打评论标记驱动修改、生成三版实时页面供挑选、在运行中的应用做 A/B/C/D 对比调整。内置 Write Gate 将 Claude 的文件写入/编辑工具限制在已批准的 story、fix 或一次性通道内（shell 不受限）；提供决策记录、设计 token 固化、QA 自动记录 bug、notebook 项目记忆与 /craft:dashboard 项目可视化。通过 Claude 插件市场安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Write Gate：批准前代码库对 Claude 的文件写入工具保持只读
- 浏览器页面评论标记（annotate）实时驱动页面修改
- Mockup 漏斗：一次生成三个实时页面并按视觉选择
- 决策记忆与 taste engine 跨会话保留偏好，notebook 记录想法/todo/事实

## 适用场景

- 在已有页面上直接打标记迭代 UI 修改
- 描述页面目的后从多个实时 mockup 方案中挑选
- 用带写入门控的工作流让 agent 规划、构建并测试功能

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L32: claude plugin marketplace add drobins25/craft
> L201: Most agent frameworks treat the model as fixed and harden the harness around it: prompt scaffolding, retry logic, 

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-12-07"]
    y-axis "stars" 68 --> 75
    line [69, 73, 74, 74]
```

2026-11-07 69 → 2026-12-07 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `7e286a254411` · [字段定义](../../DATASET.md)*
