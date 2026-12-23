# Vxtzq/CrowdGPT

⭐ 688 · HTML · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**志愿者捐出电脑算力、协作训练语言模型的客户端**

分布式协作训练项目的客户端仓库：志愿者机器向协调服务器领取任务，两台硬件匹配的机器下载同一份模型权重（Crowd-v1.7，约 1.01B 参数），在相同数据切片上以相同种子训练并分块上传权重增量，由服务器合并发布。客户端只接收权重与数据，不执行服务器下发的代码，更新经维护者签名校验。提供桌面应用、headless、浏览器模式，含 Rust/Burn 的实验性 Flash 安装。协调服务器在独立的 CrowdGPT-Server 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双志愿者配对训练并合并权重增量的协作机制
- 支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 多后端
- 客户端只接收权重与数据，更新需维护者签名校验
- 提供离线回放（crowdgpt-offline-round）与 --doctor 诊断

## 适用场景

- 把闲置 GPU/CPU 机器加入协作训练池
- 无显示器服务器上以 headless/匿名模式持续训练
- 本地离线复现完整训练回合用于调试与研究

## 场景标签

 · 领域:AI 训练基础设施/分布式计算

## 证据(README 行号)

> L22: CrowdGPT trains a language model on computers lent by volunteers. This repository holds the client: the desktop app
> L26: The client asks the coordinator for a task and joins a pool with another volunteer whose hardware matches. Both dow

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 184 --> 733
    line [229, 231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660, 671, 674, 678, 683, 684, 688]
```

2026-11-24 229 → 2026-12-23 688（+459）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c245f2060b94` · [字段定义](../../DATASET.md)*
