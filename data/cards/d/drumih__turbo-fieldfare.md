# drumih/turbo-fieldfare

⭐ 7,516 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/drumih/turbo-fieldfare) · 个人维护

**让 8GB 内存 Apple Silicon Mac 运行 Gemma 4 26B 推理的 Swift+Metal 运行时**

TurboFieldfare 是针对 Gemma 4 26B-A4B 的专用推理运行时，包含 Swift 库、Metal 内核、流式安装器、CLI、原生 Mac 应用与回环 OpenAI 兼容服务器。机制上不整载 14.3 GB 模型，而是常驻 1.35 GB 共享核心与 FP16 KV cache，按 token 从 SSD 流式读取所需专家，使权重占用约 2 GB。仅支持 arm64 与 macOS 26/Metal 4；文本推理 M1 可用，图像视觉塔需 M2 及以上；应用与 CLI 不执行工具，仅服务器返回工具调用供客户端执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家按 token 从 SSD 流式加载，权重常驻约 2 GB 内存
- 流式安装器按字节范围下载并直接重打包，不落地完整检查点
- 附带 OpenAI 兼容 Chat Completions 回环服务器（127.0.0.1:8080/v1）
- 可选视觉塔组件包（约 1.1 GB）支持图像输入

## 适用场景

- 在小内存 MacBook 上本地运行 Gemma 4 26B 指令模型
- 通过本地 OpenAI 兼容接口为客户端提供推理服务
- 离线生成文本并上传图片做视觉问答

## 场景标签

`推理引擎` `模型量化` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L27: without loading the entire 14.3 GB model into memory. It keeps the shared
> L32: The runtime, streaming installer, CLI, and native Mac app are written in Swift
> L89: |`TurboFieldfareServer`|Loopback OpenAI-compatible Chat Completions server|

## 星数曲线

```mermaid
xychart-beta
    title "drumih/turbo-fieldfare 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7481 --> 7519
    line [7484, 7486, 7488, 7487, 7490, 7496, 7498, 7499, 7500, 7499, 7503, 7502, 7504, 7505, 7507, 7510, 7511, 7510, 7511, 7513, 7515, 7514, 7513, 7514, 7516, 7516]
```

2026-12-04 7,484 → 2027-01-02 7,516（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5d8e05edb6cb` · [字段定义](../../DATASET.md)*
