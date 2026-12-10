# openyida/openyida

⭐ 237 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/openyida/openyida) · [官网](https://demo.aliwork.com/o/openyida/helpCenter) · 组织维护 · 中文 README

**让 AI 编码代理通过 CLI 创建宜搭应用的桥接工具**

OpenYida 是一个面向开发者的 Node.js CLI，充当 AI 编码工具与阿里宜搭（Yida）平台之间的桥接层：代理通过 openyida 命令创建应用与表单、检查 schema、生成 React 页面、编译发布并诊断问题，产出仍是可在宜搭平台继续编辑的原生应用。登录走钉钉 OAuth 或设备码流程，支持 QwenWork 沙箱身份；可选安装钉钉 Workspace CLI（dws）以使用数字员工审批等技能。全局安装默认每日检查并自动更新，可用环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 AI 编码代理提供稳定 CLI：创建应用/表单/流程、生成页面、编译发布
- 支持 Codex、Claude Code、Cursor、QwenWork、Qoder 等 9 种编码工具
- OAuth/设备码/QwenWork 沙箱多种登录与多 profile 切换
- 可选集成钉钉数字员工审批技能与 A2UI 消息能力（需另装 dws）

## 适用场景

- 用自然语言让编码代理生成 CRM、审批流等宜搭应用
- 对已有宜搭应用做外观改造并保留业务逻辑与备份
- 通过钉钉数字员工连接宜搭工作流做初审与跟催

## 场景标签

`工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: **AI-native CLI for building applications with AI Yida.**
> L21: OpenYida is a bridge between AI coding tools and Yida. It gives agents a stable `openyida` CLI to create resources,
> L7: OpenYida connects AI coding agents with AI Yida, so developers can create apps, forms, workflows, custom pages, repo

## 星数曲线

```mermaid
xychart-beta
    title "openyida/openyida 星数(近 7 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-20", "2026-12-03", "2026-12-09", "2026-12-10"]
    y-axis "stars" 230 --> 238
    line [231, 232, 233, 234, 236, 237, 237]
```

2026-11-11 231 → 2026-12-10 237（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1c575640737e` · [字段定义](../../DATASET.md)*
