# Ron-warrior/glint

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Ron-warrior/glint) · 个人维护

**在 Poco F6 手机上本地运行 Muse Glimmer 1.5 30B 的 Rust 推理引擎与 Android 应用**

以 Rust 从零实现的推理引擎，读取 Meta 的 INT4 量化权重（不做重量化），通过层流式加载从 UFS 读取权重以适配 12 GB 内存的限制，并使用 Meta 的 DFlash-2 草稿模型做投机解码。包含 CLI、OpenAI 兼容本地服务器（/v1/chat/completions、SSE）以及 Kotlin/Compose 的 Android 应用，应用可从 Hugging Face 直接下载模型并以前台服务运行引擎。针对 Snapdragon 8s Gen 3 做了大核绑定、UFS 读取与 Adreno GPU（OpenCL）调优。仅支持指定机型与指定模型，暂无图像/视频输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按字节读取 Meta 训练时的 INT4 权重格式（fractional_q4、动态 INT8 激活量化）
- 层流式加载：64 KiB 对齐分区 + O_DIRECT 并行预读，将 14.4 GB 模型装入 7–8 GB 可用内存
- DFlash-2 15-token 块投机解码，拒绝采样保持输出分布一致
- CLI 提供 chat/serve/convert/tune 命令，serve 为 OpenAI 兼容本地服务器

## 适用场景

- 在 Poco F6/Redmi Turbo 3 上离线运行 Muse Glimmer 1.5 30B 对话
- 通过本地 OpenAI 兼容接口接入其他客户端调用该模型
- 在 Termux/adb 环境以静态 musl 二进制运行引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A from-scratch Rust inference engine and Android app for **Meta's Muse Glimmer 1.5 30B**,
> L39: - `crates/glint-core` — engine: `q4.rs` kernels, `model.rs` forward pass, `store.rs`
> L42: - `crates/glint` — CLI + OpenAI-compatible local server (`/v1/chat/completions`, SSE).

## 星数曲线

```mermaid
xychart-beta
    title "Ron-warrior/glint 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3d14a35bfff5` · [字段定义](../../DATASET.md)*
