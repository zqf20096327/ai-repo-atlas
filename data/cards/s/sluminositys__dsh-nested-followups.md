# sluminositys/dsh-nested-followups

⭐ 54 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/sluminositys/dsh-nested-followups) · 个人维护

**给 DeepSeek Harness 加对话任意回答递归分支追问的插件**

一个 DeepSeek Harness 插件，从会话中任意已完成回答创建隔离的追问分支，且分支内任意回答可再次成为分支点，无插件定义的深度限制；每级分支仅继承祖先路径，主任务历史保持线性不被写入。分支工具运行时强制只读（允许 read/grep/glob 等读取类工具，写入与未知工具默认拒绝），并保持请求前缀字节一致以支持提供商前缀缓存。提供 Tree View 界面与渐进折叠、搜索、小地图等，npm 包安装或源码构建，兼容 DSH 多个版本线。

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

- 任意层级的回答均可递归成为隔离分支点，无插件深度限制
- 分支为真实 DSH 会话，消息不回流主任务或兄弟分支
- 分支工具运行时只读执行，保护共享工作目录
- 请求前缀与父分支字节一致，支持提供商前缀缓存复用

## 适用场景

- 在长任务对话中对某个回答单独追问而不污染主对话
- 对追问结果继续嵌套追问形成树状探索
- 需要分支历史跨重启保留并可视化管理的会话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: A DeepSeek Harness plugin
> L12: while the main task stays linear and untouched.
> L125: |**dsh-nested-followups**|**Exact ancestor path**|**Yes**|**Yes—recursively, with no fixed depth**|**Yes**|

## 星数曲线

```mermaid
xychart-beta
    title "sluminositys/dsh-nested-followups 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 48 --> 56
    line [50, 49, 51, 52, 53, 54, 55, 53, 54, 54]
```

2026-11-01 50 → 2026-12-04 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d742c503e53c` · [字段定义](../../DATASET.md)*
