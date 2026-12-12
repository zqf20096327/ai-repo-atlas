# mai211/flux-1-dev-gguf-portable-dararin

⭐ 109 · HTML · 推送 2026-12-10 · [GitHub](https://github.com/mai211/flux-1-dev-gguf-portable-dararin) · 个人维护

**为 Windows 用户提供 Flux.1 Dev 的 GGUF 量化权重包**

提供 FLUX.1 dev 模型的 GGUF 量化权重，12B 参数 transformer 以降低数值精度的方式存储，使其能装入消费级 GPU 显存；权重需配合 ComfyUI 或 WebUI 中的匹配 loader 节点加载，通过提示词控制画面内容与文字，支持 guidance scale、采样步数与 seed 控制。以 Windows x64 便携目录形式分发，运行时与模型文件放在同一目录，需要联网获取应用，README 还包含写入保护、HDR 黑屏等故障排查条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 量化权重使 12B 模型适配较小显存
- 配套 ComfyUI GGUF loader 节点用于采样工作流
- 便携式 Windows x64 目录布局，本地目录直接运行
- 提供写入保护、HDR 黑屏、设备未就绪等故障排查

## 适用场景

- 在消费级显卡上本地运行 FLUX.1 dev 生成图像
- 在 ComfyUI 节点图中加载量化检查点做采样工作流
- 通过提示词与 guidance scale 控制图像输出

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L15: Generating images on a local machine starts by loading a quantized FLUX.1 dev checkpoint, which trades a little num
> L21: |GGUF quantized weights|Stores the 12B transformer at reduced precision so it fits smaller VRAM budgets.|

## 星数曲线

```mermaid
xychart-beta
    title "mai211/flux-1-dev-gguf-portable-dararin 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 108 --> 110
    line [109, 109]
```

2026-12-10 109 → 2026-12-12 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `8c307d95ff62` · [字段定义](../../DATASET.md)*
