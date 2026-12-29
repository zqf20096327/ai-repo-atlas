# mightystudios/StrixHaloCluster

⭐ 14 · Shell · 推送 2026-12-18 · [GitHub](https://github.com/mightystudios/StrixHaloCluster) · 个人维护

**把两台 Strix Halo 主机组成带统一 API 的本地 LLM 推理集群**

面向 Bosgame M5（Strix Halo 平台）双节点集群的部署与运维脚本集：一条脚本从全新 Ubuntu 安装完成私有 USB4 链路、ROCm、llama.cpp、ComfyUI 及相关服务配置；控制器持有唯一模型副本，对端经 NFS 读取；槽位感知路由器通过单一 OpenAI 兼容端点在两台推理服务器间原子分配空闲槽位；附 Gradio 仪表盘监控健康、内存、温度与吞吐。仅面向可信局域网，未做互联网暴露的安全加固。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双节点共享单一模型库，对端经 USB4 NFS 读取避免重复存储
- 槽位感知路由器暴露单一 OpenAI 兼容端点，按槽位原子分配请求
- Gradio 仪表盘聚合节点健康、内存、温度、USB4 链路与容量测试
- 脚本自动配置私有 USB4 链路、ROCm、llama.cpp、ComfyUI 与远程桌面/文件夹共享

## 适用场景

- 用两台 Strix Halo 迷你主机搭建 24/7 本地推理集群
- 家庭局域网内通过统一端点调用 LLM 并行运行 ComfyUI
- 在仪表盘上监控集群资源与各节点推理吞吐

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: These are the scripts I use to run two matching instances of local LLM inference and ComfyUI side by side, with shar
> L17: - **Two local inference servers.** Each node loads the shared artifacts into its own memory. A slot-aware router ch
> L20: - **Made for Strix Halo.** Setup scripts configure the private USB4 link, ROCm, llama.cpp, ComfyUI, and supporting 

## 星数曲线

```mermaid
xychart-beta
    title "mightystudios/StrixHaloCluster 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-17", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `eecde0748d12` · [字段定义](../../DATASET.md)*
