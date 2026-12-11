# mhif8082-lang/fih

⭐ 3 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/mhif8082-lang/fih) · 个人维护

**跑在笔记本 GPU 上的终端本地 AI 编码/研究 agent**

fih 是一个完全在本地通过 Ollama 运行的终端工作区与编码/研究 agent，面向 6–8 GB 显存的笔记本 GPU：按空闲内存调整上下文、一次只加载一个模型、在 RAM 或 GPU 温度达限时停止生成，无需云端与 API key。安全机制由应用层强制：三级访问控制、bubblewrap 沙箱执行 shell、每次文件编辑生成可 diff 与可还原的检查点。提供 TUI（主题、思考预览、资源仪表）与本地 Web UI，支持文档导入（FTS5+向量混合检索带引用）、持久化定时任务，以及带搜索引擎回退链的 Web 研究工具。仅支持 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级访问控制：read/workspace/full，workspace 模式下 shell 在 bubblewrap 沙箱中运行（无网络、无 home 目录）
- 每次文件编辑可检查点 diff 与还原，并发编辑被拒绝而非覆盖
- 本地知识库：导入文本/代码/PDF，FTS5 与向量混合检索并附引用
- Web 研究工具按顺序回退 Brave/SearXNG/DuckDuckGo/Wikipedia，拒绝访问本地与私有网络地址

## 适用场景

- 在没有云 API 的笔记本上让 agent 修复失败的测试并验证
- 把本地 PDF 与代码文档导入后做带引用的检索问答
- 在受限权限下让 agent 只读浏览或沙箱执行项目命令

## 场景标签

`编码 Agent` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L5: **A careful local AI agent for small GPUs: sandboxed, checkpointed, offline-first.**
> L8: machine through Ollama. It is built for 6–8 GB laptop GPUs:
> L55: module available. Install and start Ollama

## 星数曲线

```mermaid
xychart-beta
    title "mhif8082-lang/fih 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `05537cf01778` · [字段定义](../../DATASET.md)*
