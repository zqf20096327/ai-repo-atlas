# gnovotny/karst

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/gnovotny/karst) · [官网](https://karstbox.port80.ch) · 个人维护

**面向开发者的 AI 全栈 Web 应用构建平台，运行中应用持续重塑**

Karst 是一个实验性 AI 构建器与平台，用于构建全栈 Web 应用与网站。核心机制：Agent 通过源码编辑、IR 结构化操作和模板填充三类路径创作 TypeScript 与 Solid 2.0 代码，所有变更经过 gate（依赖解析、类型检查、影响评估）准入后以解释执行方式流式更新运行中的应用，保留 UI 状态。浏览器沙箱内运行完整栈（服务、数据库），支持修订历史回滚、一键部署到 Cloudflare Workers，以及导出为 Vite 项目。README 明确标注 pre-release，不适用于生产环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 通过源码编辑/IR 结构化操作/模板填充三条路径创作应用
- edit→gate→deliver 循环：变更流式预览、准入检查、实时交付并保留 UI 状态
- 浏览器沙箱内运行项目服务、服务器代码与 SQLite 数据库，无需安装
- 修订历史自动记录，可回滚到早期版本；一键部署到 Cloudflare Workers

## 适用场景

- 在浏览器中通过对话让 Agent 构建全栈 Web 应用
- 运行中的应用持续迭代且保持 UI 状态
- 将生成的应用导出为 Vite 项目在构建器之外开发
- 搭建一次性原型或用户可自定义的嵌入式子应用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An experimental AI builder and platform for full-stack web apps and websites.
> L20: With Karst, you continuously reshape the application while it runs. Agents author TypeScript and Solid 2.0 through 
> L43: - **Browser sandbox:** the entire builder runs in your browser, with no installation or

## 星数曲线

```mermaid
xychart-beta
    title "gnovotny/karst 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7d3e656b4d90` · [字段定义](../../DATASET.md)*
