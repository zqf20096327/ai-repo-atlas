# Vxtzq/CrowdGPT

⭐ 688 · HTML · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置电脑分布式训练语言模型的客户端**

CrowdGPT 的客户端仓库：志愿者出借个人计算机，与硬件匹配的另一名志愿者组队，从 Hugging Face 下载 Crowd-v1.6（658M 参数解码器，Qwen3 tokenizer）当前权重，在相同数据切片上训练并分块上传权重增量，由协调服务器合并并发布新权重。提供桌面应用、headless 与浏览器模式、安装脚本与 Docker 镜像。客户端不执行协调端下发的代码，更新需维护者签名验证。GPL-3.0 许可。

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

- 双志愿者配对训练同一数据切片、上传权重增量由服务器合并
- 支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 多后端，无 GPU 也可参与
- 签名验证的更新机制，客户端不执行协调端下发代码
- 提供离线回合模拟（crowdgpt-offline-round）用于本地测试

## 适用场景

- 把闲置 GPU/CPU 机器贡献给分布式模型训练
- 无显示器服务器上以 headless 模式持续训练
- 本地复现完整训练回合做开发调试

## 场景标签

`模型训练` · 领域:训练与推理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b8394825941e` · [字段定义](../../DATASET.md)*
