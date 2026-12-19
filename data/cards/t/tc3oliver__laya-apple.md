# tc3oliver/laya-apple

⭐ 30 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/tc3oliver/laya-apple) · 个人维护 · 中文 README

**在 Apple Silicon 上用 GPU 与神经引擎协同运行 Laya 推理的运行时**

面向 Apple Silicon Mac 用户的 Laya 模型运行时：在 MLX GPU 与 Apple Neural Engine 间按请求路由，ANE 工件须先通过本机 FP16 parity gate 才启用；短请求走 ANE、长/多问题请求留在 GPU，支持 execution="workers" 双引擎并发、路由原因记录、按语言路由与预构建工件下载并在本机重复校验。预构建工件仅覆盖 M4 Max+coremltools 9.0 的 macOS 26/27 配置，其他机器需本地构建（convert extra），首次 Core ML 加载仍需设备端编译。通过 PyPI 安装，附带本地 Jev 兼容服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ANE 工件通过本机 parity gate 校验后启用，每个结果记录设备与 routing_reason，显式指定 ANE 失败时抛异常而非静默回退
- GPU+ANE 双引擎并发 serving（execution="workers"，线程安全 submit）
- 预构建 ANE 工件下载后在本机重复完整性、平台、parity 与 placement 校验
- 本地 Jev 兼容服务器 laya-apple serve 与 uvx switchyard 基准演示

## 适用场景

- 在 Apple Silicon Mac 上同时利用 GPU 与神经引擎运行 Laya 推理
- 为现有 Jev 客户端提供本地兼容的服务端
- 在自己的 Mac 上校验/构建 ANE 工件并参与社区基准矩阵

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Laya answers typed questions about a context (`choice`, `score`, `noul`) in one forward pass.
> L14: laya-apple runs upstream Laya on both engines and picks one per request.
> L26:  85 decisions. laya-apple uses an ANE artifact only after it passes a parity gate on your

## 星数曲线

```mermaid
xychart-beta
    title "tc3oliver/laya-apple 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-19"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-20 28 → 2026-12-19 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `de81be0fc830` · [字段定义](../../DATASET.md)*
