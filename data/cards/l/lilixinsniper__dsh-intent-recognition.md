# lilixinsniper/dsh-intent-recognition

⭐ 3 · JavaScript · MIT · 推送 2026-11-03 · [GitHub](https://github.com/lilixinsniper/dsh-intent-recognition) · 个人维护

**DSH 插件：五层意图识别流水线与场景/意图管理界面**

作为 DeepSeek Harness（DSH）插件运行，提供规则、pgvector 向量检索、Jev 评分、微调仲裁与 LLM 兜底的五层意图识别流水线，每层可按服务独立开关。基础版用本地 JSON 文件零配置起步，进阶版页面内升级到 PostgreSQL + pgvector 并自动迁移数据。管理界面覆盖意图目录、Excel 导入导出、模型配置与向量调试；运行中的服务可注册为 agent 工具、Cordis 服务或独立 API 供调用。需 Node.js ≥ 20 与 DSH 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五层识别流水线（规则/向量检索/Jev/微调/LLM 兜底），每层可按服务开关
- 基础版本地文件零配置，进阶版 PostgreSQL + pgvector 页面内升级且数据自动迁移
- 运行服务自动注册为 intent_recognize_<slug> agent 工具，支持 workflow/subagent/Cordis 路由
- 意图目录支持 Excel 导入导出、内置测试控制台与调用日志

## 适用场景

- 为 DSH 主 agent 的对话路由做意图分类
- 管理多场景意图库并按场景开放 API 服务
- 进阶版用向量检索处理表述多样的意图匹配

## 场景标签

 · 领域:LLM 生态/意图识别

## 证据(README 行号)

> L5: A DeepSeek Harness (DSH) plugin: five-layer intent recognition pipeline + scenario/intent management UI + dual-editi
> L23: |**Agent tool** (recommended)|each running service registers `intent_recognize_<service-slug>`; high-confidence hit

## 星数曲线

```mermaid
xychart-beta
    title "lilixinsniper/dsh-intent-recognition 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8d3da67e8791` · [字段定义](../../DATASET.md)*
