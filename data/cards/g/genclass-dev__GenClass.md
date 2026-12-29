# genclass-dev/GenClass

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/genclass-dev/GenClass) · [官网](https://genclass.dev) · 组织维护

**给 web 应用实时发现并自动修复前端 bug 的浏览器端脚本**

以 @genclass/runtime 浏览器库与配套 CLI 组成的前端运行时：在用户设备上以 JavaScript 运行小型决策模型，实时报告竞态类 bug（过期响应、重复提交、状态不一致、失败风暴），每条报告附带证据；默认只观察（observe），guard 模式需手动开启，heal 为实验性。提供会话回放、热力图（beta）与 bug 追踪；支持 React/Next.js/Vue/SvelteKit/Angular/Solid 与纯 HTML 应用，通过 npm/CDN/脚本标签接入，含免费账户起步的付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端小型模型实时诊断竞态类 bug，报告附证据
- observe/guard/heal 三级模式，默认不改动任何请求与状态
- 自动发现 React/Redux/Zustand 状态，其余状态可手动注册
- npx CLI 提供引导式安装、dashboard 与 suggest 命令，并与编码 agent 协作

## 适用场景

- 上线后实时发现 web 应用的过期响应与重复提交问题
- 通过 npx genclass scan 无侵入审计页面视觉 bug
- 让 Claude Code 等 agent 接入安装与配置流程
- 低性能预算项目使用 lite 安装按页面比例加载

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: **GenClass Runtime (`@genclass/runtime`) is an open-source (Apache-2.0) browser library that reports race condition
> L19: once, and each report comes with its evidence. By default it only reports (`observe`): it never holds, delays or ch
> L51: With a coding agent (Claude Code, Cursor, Codex), tell it to run `npx genclass status --json` and then

## 星数曲线

```mermaid
xychart-beta
    title "genclass-dev/GenClass 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-23", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `197ac57c14dc` · [字段定义](../../DATASET.md)*
