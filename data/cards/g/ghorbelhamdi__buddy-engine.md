# ghorbelhamdi/buddy-engine

⭐ 11 · C++ · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ghorbelhamdi/buddy-engine) · [官网](https://github.com/ghorbelhamdi/buddy-android) · 个人维护

**在 Android 手机上离线运行 Qwen4-35B-A3B 的推理引擎**

C++20 从零编写的本地 LLM 推理引擎，在 Android 手机上离线运行 Qwen4-35B-A3B（MoE 模型）。机制：密集层跑 Vulkan GPU 计算；256 个专家由路由器选中后从存储流式读取，常用的留缓存供 GPU 直接读；prompt 按层分批读取；草稿头推测解码；温度过高时降速暂停。模型文件 31 GB，内存占用约 6 GB。Termux 下源码编译，内置仅本机访问、OpenAI 兼容的聊天服务器。README 声明仅在 Snapdragon 8 Gen 3 一台设备上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 密集层跑 Vulkan GPU，专家从存储流式读取并 GPU 直接缓存
- 草稿头推测解码（每步两个 token）与温度监控降速
- 内置 127.0.0.1 的 /v1/chat/completions 服务器，支持流式与工具调用
- C++20 编写，除系统外无运行时依赖，Apache-2.0

## 适用场景

- 在 Android 手机上离线运行 35B MoE 大模型
- 为手机本地应用提供 OpenAI 兼容的聊天接口
- 在其他 ARM 手机上尝试运行并反馈测试结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Runs **Qwen4-35B-A3B on an Android phone**, offline. It is the engine behind Qwen4 in
> L9: - **The dense layers run on the GPU** (Vulkan compute): attention, the recurrent layers, the output head.
> L80: `serve` is a chat server on this phone only (127.0.0.1), with the usual `/v1/chat/completions`, streaming and tool 

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-engine 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 12
    line [4, 5, 8, 10, 11, 11]
```

2026-12-19 4 → 2027-01-02 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3dcfa0fc40ea` · [字段定义](../../DATASET.md)*
