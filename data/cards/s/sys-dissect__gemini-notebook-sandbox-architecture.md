# sys-dissect/gemini-notebook-sandbox-architecture

⭐ 9 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sys-dissect/gemini-notebook-sandbox-architecture) · 组织维护

**对 NotebookLM 执行沙箱的实证系统架构拆解研究报告**

该仓库是一份系统研究文档集：从 NotebookLM 执行单元内部对 Google 的 Gemini Notebook 沙箱进行非侵入式黑盒测量，覆盖 gVisor/Sentry 系统调用隔离、9P 存储路径、13.8 MB Go 编排器二进制与逆向重建的 sandbox_rpc.proto 协议。内容按三级证据框架（直接观测/架构推断/平台定义）分类，附可复现的 Python 探针脚本，脚本须在 NotebookLM 单元内运行而非本地机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱内实测 syscall 延迟、9P 存储惩罚、内存上限等系统指标
- 对 13.8 MB 未剥离 Go 编排器二进制的逆向与符号清单
- 从二进制内嵌 FileDescriptorProto 重建 sandbox_rpc.proto 模式
- Google Jules / Gemini Spark / NotebookLM / Meta Muse 沙箱架构对比矩阵

## 适用场景

- 了解 NotebookLM 代码执行单元的隔离与网络限制机制
- 复现或扩展针对 agent 沙箱的实证测量方法
- 参考不同 AI 代码执行沙箱的架构差异

## 场景标签

`网络安全` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Independent black-box verification and empirical systems measurements of Google's **Gemini Notebook / NotebookLM** e
> L38: All statements, measurements, and logs in this study are categorized according to a strict three-tier evidential fr
> L91: The probe scripts in `scripts/` (mirrored under `part1-the-cage/scripts/`) are standalone Python 3 and are meant to

## 星数曲线

```mermaid
xychart-beta
    title "sys-dissect/gemini-notebook-sandbox-architecture 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-18 9 → 2026-12-23 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9cd508cf52a3` · [字段定义](../../DATASET.md)*
