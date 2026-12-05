# openyida/openyida

⭐ 236 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/openyida/openyida) · [官网](https://demo.aliwork.com/o/openyida/helpCenter) · 组织维护 · 中文 README

**连接 AI 编码代理与宜搭的 CLI：对话式生成低代码应用**

OpenYida 是一个 npm 分发的 CLI 工具，充当 AI 编码代理与钉钉宜搭平台之间的桥接层：代理通过 `openyida` 命令创建应用与表单、检查 schema、生成 React 自定义页面、编译发布、管理流程/连接器并诊断环境问题，产出物仍是原生宜搭应用。支持 OAuth 与设备码登录，覆盖钉钉与 QwenWork 组织；列出的 9 种 AI 编码工具均为 Full support。要求 Node.js >=18；Playwright 默认不安装，DingTalk Workspace CLI 为独立可选组件。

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

- 为代理提供 openyida/yida 双命令 CLI，覆盖应用、表单、页面、流程、数据、集成、运维 7 类能力
- OAuth/设备码登录，支持钉钉与 QwenWork 组织及多 auth profile 切换
- 20 种业务字段类型的 create-form 定义与 React 页面 lint/编译/发布链路
- Codex 安装后自动导入本地插件，可通过 @宜搭 附加上下文

## 适用场景

- 用聊天式开发流程在宜搭搭建 CRM、审批等业务应用
- 对已有宜搭应用做外观改版并在修改前备份
- 将钉钉数字员工接入宜搭审批流做预审与跟催

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **AI-native CLI for building applications with AI Yida.**
> L21: OpenYida is a bridge between AI coding tools and Yida. It gives agents a stable `openyida` CLI to create resources,
> L176: The agent can then call OpenYida commands to create the application, generate source files, publish pages, and ret

## 星数曲线

```mermaid
xychart-beta
    title "openyida/openyida 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-20", "2026-12-03", "2026-12-05"]
    y-axis "stars" 227 --> 237
    line [230, 228, 231, 232, 233, 234, 236, 236]
```

2026-11-02 230 → 2026-12-05 236（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2cb8dc7b711b` · [字段定义](../../DATASET.md)*
