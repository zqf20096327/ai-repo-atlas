# hyperionaidev/smolmaxxing

⭐ 1,205 · Objective-C++ · MIT · 推送 2026-12-03 · [GitHub](https://github.com/hyperionaidev/smolmaxxing) · [官网](https://hyperion-ai.com/products/smolmaxxing) · 个人维护

**在电视盒、旧手机等极小硬件上运行大模型的 llama.cpp 补丁与实测数据集**

以 llama.cpp 补丁为核心的项目：通过为特定 CPU（Cortex-A55、Apple A7 等）定制 1-bit/2-bit 内核、裁剪低频词表行、MoE 专家按需从闪存分页读取、稠密模型流式加载等手段，让 260K 到 80B 参数的模型在 1 GB 左右 RAM 的设备上运行。README 记录了 8 台设备（电视盒、越狱 iPad/Kindle、手机等）的实测速度，含 setup 文档、SmolChat 离线 TV 应用、benchmark 结果与 171 次实验笔记，并接受社区提交数据。模型文件从 Hugging Face 下载，多数设备路径需要打过补丁的 llama.cpp。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 llama.cpp 的补丁：1-bit 查表内核、2-bit/ternary 重打包格式（含无 dotprod 的 A7 版本）
- MoE 专家分页器：常用专家驻留 RAM、其余从闪存按需读取并预取下一层
- headless 模式停止 launcher 与 Google 服务以释放内存
- 8 台设备的逐台实测结果与可复现的 setup 文档、benchmark 日志

## 适用场景

- 在电视盒或旧手机上离线跑本地聊天模型
- 在越狱的旧 iPad/Kindle 上复现极限小内存推理
- 参照 171 次实验笔记学习低资源推理优化技术
- 为自己的小设备跑分并提交结果

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L80: All of it is a patch on llama.cpp. The main ideas:
> L84: - **Experts paged from flash.** A mixture-of-experts model only uses a few experts per token. We keep the popular o
> L10: **Run the biggest language model you can on the smallest hardware you own.**

## 星数曲线

```mermaid
xychart-beta
    title "hyperionaidev/smolmaxxing 星数(近 19 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 570 --> 1262
    line [627, 688, 740, 875, 963, 996, 1026, 1059, 1087, 1107, 1123, 1131, 1144, 1154, 1160, 1168, 1176, 1189, 1205]
```

2026-11-13 627 → 2026-12-04 1,205（+578）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b078d1b0d85a` · [字段定义](../../DATASET.md)*
