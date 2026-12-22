# Itachi-1824/goblin-ai

⭐ 20 · JavaScript · NOASSERTION · 推送 2026-11-20 · [GitHub](https://github.com/Itachi-1824/goblin-ai) · 个人维护

**开发者通过 Python/HTTP 无账号免费生成 AI 图像**

Python 库与本地服务，通过上游免费服务生成图像，无需账号或个人 API key；提供 Python API、REST API、CLI 与本地浏览器 UI，支持 30+ 模型别名（flux/anime/realistic/sd）。首次使用自动配置并托管会话。附带本地图像处理：PNG 增强、插值与多种神经网络超分预设（SPAN/MoSR/RealPLKSR/DAT2），需额外安装 CPU/GPU 推理后端。发布平台编译 wheel，采用专有许可证；生成依赖上游服务，可用性受其影响。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装后无需账号/API key 即可生成图像，会话托管复用
- 提供 Python API、REST API、CLI 与浏览器 UI 四种入口
- 本地超分后端可选 CUDA/CoreML/DirectML 加速
- 模型别名目录与自动模型路由（auto_map/detect_model）

## 适用场景

- 在 Python 脚本或批量流程中免费生成图像
- 本地起一个 REST 服务给其他程序调用图像生成
- 为生成的图片做放大与增强处理
- 通过浏览器 UI 快速试不同模型和提示词

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L15: Generate AI images from Python or a local browser interface, with optional CPU/GPU upscaling. No account or persona
> L51: `generate()` returns image bytes. Use `enhance_output=False` to keep the provider's original bytes. Model aliases i
> L109: Report a minimal example with Goblin/Python versions, OS and chosen extra in the issue tracker. Keep credentials a

## 星数曲线

```mermaid
xychart-beta
    title "Itachi-1824/goblin-ai 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `06e4a77ab1c4` · [字段定义](../../DATASET.md)*
