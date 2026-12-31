# xm6018924/BSAI-ComfyUI-RealtimeTryOn

⭐ 4 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/xm6018924/BSAI-ComfyUI-RealtimeTryOn) · 个人维护 · 中文 README

**ComfyUI 实时虚拟试衣插件：摄像头/视频流实时换装**

ComfyUI 自定义节点插件，接入 WearAct-480p（Wan2.2-TI2V-5B 蒸馏）与 LocAvatar 的 C++/CUDA FP8 原生推理引擎，不依赖 PyTorch。摄像头或本地视频输入，输出穿上所选服装的实时画面，支持换装、录制 H.264 视频、TCP/WebSocket 流式协议、丢帧保实时策略。提供八套示例工作流，录制产物可衔接 H3 二采精修。限制：需 NVIDIA GPU（sm_80–sm_120），显存约 11.7GB，需下载约 6.2GB 权重，720p 档不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 exe 内含七套 CUDA 架构 fatbin 与 PTX，按 nvidia-smi 算力自动挑选引擎
- 摄像头/视频实时换装，480×832 档实测 compute 19.6fps、e2e 中位 688ms
- TCP 长连接复用 KV cache，落后丢帧不排队，读线程与计算重叠
- 支持局域网远程引擎模式与录制 mp4 接 H3 二采精修

## 适用场景

- 用摄像头实时试穿衣橱里的服装并录制出片
- 上传固定视频素材对比不同服装的上身效果
- 笔记本连台机 4090，把试衣计算放到远程引擎跑
- 录制结果导入 H3 工作流做二次采样精修

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI 里的实时虚拟试衣**：摄像头或本地视频进，穿上指定衣服的实时画面出，录下来可直接进 H3 二采精修。
> L4: 引擎基于 WearAct-480p（Wan2.2-TI2V-5B 蒸馏）+ LocAvatar 的 C++/CUDA FP8 原生推理，不走 PyTorch，单卡 24G 可跑、显存约 11.7GB。
> L85: - **ComfyUI 顶栏「🪄 实时试穿」**（`web/tryon_entry.js` 注入）→ `/bsai_tryon`

## 星数曲线

```mermaid
xychart-beta
    title "xm6018924/BSAI-ComfyUI-RealtimeTryOn 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `1a742a4053ef` · [字段定义](../../DATASET.md)*
