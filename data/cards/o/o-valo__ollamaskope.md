# o-valo/ollamaskope

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/o-valo/ollamaskope) · 个人维护

**给 Ollama 运维者的模型列表网页管理工具**

纯 Python 3 标准库实现的 Web 工具：连接一个或多个 Ollama 端点，展示模型列表，可将模型导出为可编辑 Modelfile、从 Modelfile 重建模型、删除模型、跨端点部署（按 parent_model 决定 pull 或重建）、后台导入 ollama.com 模型，并提供流式 Chat 标签页。不执行推理，仅通过 HTTP 调用 Ollama API；读写模式 5 分钟自动回退，无登录机制故默认只监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型列表/依赖关系视图/Modelfile 编辑与导出
- 跨端点部署：按 parent_model 区分 pull/重建/GGUF 路径
- 后台导入任务（可取消，12 小时后清理）与流式 Chat
- 纯标准库，无 Flask/Node 依赖，install.sh 与 curl 一行安装

## 适用场景

- 在网页上集中查看和管理多个 Ollama 端点的模型
- 把一个端点上的模型部署（roll out）到另一个端点
- 临时向端点拉取 ollama.com 上的模型并观察进度
- 快速在浏览器里与端点上的模型对话测试

## 场景标签

 · 领域:LLM 基础设施/模型管理工具

## 证据(README 行号)

> L5: # Ollamaskope – model list of an Ollama endpoint as a web tool
> L11: onto another endpoint. Pure Python 3 (standard library), no Flask, no
> L14: The tool does not run inference and therefore does not belong on an inference

## 星数曲线

```mermaid
xychart-beta
    title "o-valo/ollamaskope 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `66e47c0804de` · [字段定义](../../DATASET.md)*
