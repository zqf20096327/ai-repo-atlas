# Anionex/qwen4-mac-recipes

⭐ 40 · Metal · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Anionex/qwen4-mac-recipes) · 个人维护 · 中文 README

**Qwen4-35B-A3B 在 Apple Silicon Mac 上的推理调优配方与实测**

面向在 Apple Silicon Mac 上本地运行 Qwen4-35B-A3B 的用户，提供混合精度权重量化方案、Splash 引擎构建脚本、本地 API 启动配置，以及在 M5 Pro（48 GB 统一内存）上的 DFlash2 草稿、Engram 缓存、NVFP4 KV 缓存等配置的逐项实测数据。附带从分片合并权重、制作 OpenUncensored 编辑副本的脚本与 50 题拒答对照。限制：macOS 26.4+、需 Xcode 与 Metal Toolchain，实测数据来自单一机型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合精度权重量化方案（路由专家 4/5-bit、注意力与输出头 8-bit）
- Splash 引擎构建脚本与 DFlash2、NVFP4 KV、Engram 缓存等启动配置
- M5 Pro 48 GB 上的 prefill/decode 逐项计时与内存实测数据
- merge.py/generate.py 脚本支持权重合并校验与短提示验证

## 适用场景

- 在 Apple Silicon Mac 上搭建本地 Qwen4 推理 API
- 参考量化与缓存配置在自己机型上做性能调优
- 制作去掉拒答行为的 OpenUncensored 权重副本

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # Qwen4-35B-A3B 在 Mac 上的推理配方与实测
> L3: 在 Apple 芯片 Mac 上运行 Qwen4-35B-A3B，支持文本和图片。正式发布的混合精度权重可从 ModelScope 或 Hugging Face 直接下载。使用 DFlash2 时另下草稿模型。下载与安装
> L13: - **Pi 三题合计 110.1 tok/s，1M 满窗仍有 72.9 tok/s。** 普通版使用 DFlash2、NVFP4 KV 和 128K 窗口，Pi 开启 `xhigh`，三题各跑两轮，按总解码时间合计，6 次中有 

## 星数曲线

```mermaid
xychart-beta
    title "Anionex/qwen4-mac-recipes 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 17 --> 42
    line [19, 40]
```

2026-12-07 19 → 2026-12-09 40（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `65b073114a16` · [字段定义](../../DATASET.md)*
