# joel-gennari/Qwen4_Jetson_NX_16GB_GA1A

⭐ 5 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/joel-gennari/Qwen4_Jetson_NX_16GB_GA1A) · 个人维护

**在 16GB Jetson Orin NX 上本地运行 Qwen4 的编程助手**

GA1A 是在无头 NVIDIA Jetson Orin NX 16 GB 上本地运行 Qwen4-35B-A3B IQ1_M 的编程助手：本机终端进入项目文件夹运行 ga1a，Jetson 负责推理，工作站负责文件控制。提供浏览器聊天、经认证的 OpenAI 兼容 API 端点、Cline 接入与无头任务队列；通过推测解码、前缀复用与自定义 CUDA 内核提升生成速度。安装需两台机器（Jetson 与 Mac/Linux/Windows 工作站）各运行一条 setup 命令，Jetson 需预置 boost72 运行时与 NVMe 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 Qwen4-35B-A3B IQ1_M，OpenAI 兼容 API 端点（/v1 与 /ga1a/v1）
- 推测解码（draft model 一次验证多 token）与自定义 CUDA 内核加速
- 终端内项目文件编辑：逐轮审查 diff、批准保存、/undo 与 /remember
- 支持 Cline 接入与无头多步任务队列

## 适用场景

- 在没有云 API 的本地环境里让模型读取并修改项目文件
- 通过 SSH 从浏览器或终端连接无头 Jetson 进行代码问答
- 在编辑器中通过 Cline 调用本地模型完成持续性任务

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: GA1A runs **Qwen4-35B-A3B IQ1_M** locally on a headless **Jetson Orin NX 16 GB**. Open a terminal in a project on yo
> L131: |Headless API|Use the authenticated GA1A endpoint at `/ga1a/v1` or the raw model at `/v1`|
> L60: Type `\model` or `/model` in the **GA1A workstation terminal**. Choose **1** for the original **Qwen4** or **2** fo

## 星数曲线

```mermaid
xychart-beta
    title "joel-gennari/Qwen4_Jetson_NX_16GB_GA1A 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-18 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `620cd440c9db` · [字段定义](../../DATASET.md)*
