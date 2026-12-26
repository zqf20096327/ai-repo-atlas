# sanchezrobertodev/opsis

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sanchezrobertodev/opsis) · 个人维护

**自托管 AI 视频工作室：ComfyUI 工作流化为表单生成视频**

Opsis 是基于 ComfyUI 的自托管视频生成工作台：用户选择模型、填写简单表单即可生成视频或图片，无需手动搭建节点图。本地开源模型（Wan 2.2、LTX-2.5、FLUX.2 klein 等）以 ComfyUI 工作流形式在自有 GPU 或 RunPod 端点上运行；填入 API key 后还可调用 fal.ai、Google、Runway、ElevenLabs 等托管模型，共计 60 余个。功能覆盖镜头序列、剪辑与运动控制、对象/面部替换、角色管理与 LoRA 身份、配音配乐对口型、模板化流程等；每次请求先计价并校验日/月额度，默认 mock 模式无需 GPU 和密钥即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 ComfyUI 工作流映射为表单，模型以 YAML 注册表文件定义
- 本地模型（Wan 2.2 5B、FLUX.2 klein 4B、Qwen3-TTS、InfiniteTalk 等）在自有 GPU 或 RunPod 运行
- 托管模型接入 fal.ai、Google、Runway、ElevenLabs 等，60 余个模型，运行前计价并受额度限制
- 默认 mock 模式返回测试片段，无 GPU 无密钥也可使用

## 适用场景

- 在自有 GPU 上批量生成文生视频/图生视频短片
- 用脚本、分镜到成片的流程制作有声短片
- 设计可复用角色并在任意提示词中 @mention 引用
- 通过模板表单一键生成音乐视频、角色 vlog 等

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  The open-source AI film studio.
> L22: and the take lands in your library. You never wire a node graph. Open models such as Wan 2.2, LTX-2.5 and FLUX.2 kl
> L35: |**Create video and image**|Text or a picture to video and image across local, RunPod and hosted models, with a cam

## 星数曲线

```mermaid
xychart-beta
    title "sanchezrobertodev/opsis 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-12-07", "2026-12-10", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 15
    line [3, 4, 10, 11, 12, 13, 14, 14]
```

2026-11-12 3 → 2026-12-26 14（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `988a4858c964` · [字段定义](../../DATASET.md)*
