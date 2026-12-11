# cap-js/ai

⭐ 32 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/cap-js/ai) · 组织维护

**为 CAP 应用提供开箱即用 AI 能力的 CDS 插件**

面向 Node.js 的 CAP（SAP Cloud Application Programming Model）插件：为草稿实体自动添加基于 SAP-RPT-1 的字段值推荐（生产部署需 SAP AI Core 服务绑定，本地可用 mock）；提供 AICore CAP 服务简化 SAP AI Core 资源组、部署与配置管理；实验性支持在 SQLite 上用本地 ONNX 模型做向量嵌入，便于开发阶段测试语义搜索，生产向量负载指向 SAP HANA 向量引擎。要求 @sap/cds ^10.1 与 @cap-js/sqlite ^3.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为草稿实体自动注入 SAP-RPT-1 值帮助推荐，可用 @UI.RecommendationState 按字段开关
- 提供 AICore 服务管理 SAP AI Core 资源组、部署与配置
- SQLite 本地向量嵌入（实验性），运行真实 ONNX 模型且无需外部服务
- npx @cap-js/ai install-model 预下载模型缓存到 ~/.cds/models

## 适用场景

- CAP 应用在表单值帮助中获得推荐默认值
- 统一管理 SAP AI Core 的资源组与部署
- 开发阶段在本地 SQLite 上测试语义搜索功能

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: `@cap-js/ai` adds UI recommendations powered by SAP AI Core, simplified access to SAP AI Core resources, and vector 
> L33: The plugin provides an `AICore` CAP service for managing resource groups, deployments, and configurations:

## 星数曲线

```mermaid
xychart-beta
    title "cap-js/ai 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-12 32 → 2026-12-11 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0b2fda11e091` · [字段定义](../../DATASET.md)*
