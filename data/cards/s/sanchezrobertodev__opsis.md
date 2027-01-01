# sanchezrobertodev/opsis

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/sanchezrobertodev/opsis) · 个人维护

**自托管 AI 视频工作室：ComfyUI 工作流变成简单表单**

Opsis 是一个自托管的视频生成工作室，把 ComfyUI 工作流封装为表单，用户选择模型并设置参数即可生成视频/图像，无需手动连接节点图。本地模型（Wan 2.2、LTX-2.5、FLUX.2 klein 等）以 ComfyUI 工作流形式在本机 GPU 或 RunPod 端点运行；填入 API key 后可调用 fal.ai、Google、Runway、ElevenLabs 等托管模型，共 60 余个。功能覆盖镜头序列、角色设计（@mention、LoRA 身份）、口型同步、配音配乐、Faceless Studio、Cinema Studio（脚本→分镜→成片）、模板与媒体库。每次请求先估价并检查日/月限额；默认 mock 模式无 GPU 和 key 也能运行。安装需 Docker、Node 22+/pnpm、uv、ffmpeg；本地模型需 ComfyUI 0.34 与 12GB 以上 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 ComfyUI 工作流封装为表单，支持本地 GPU、RunPod 端点与托管 API 三类运行方式
- 60 余个模型，每次请求运行前估价并校验日/月消费限额
- 角色系统：@mention 提示、LoRA 身份训练、角色 zip 导出导入
- 脚本→分镜→镜头→成片的 Cinema Studio 与带来源研究的 Faceless Studio

## 适用场景

- 在本地 GPU 上离线生成视频和图像
- 将脚本制作成分镜并拍摄成短片
- 批量制作带旁白和解说的短视频频道内容
- 对已有视频进行物体替换、换脸和动作迁移

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  The open-source AI film studio.
> L21: Opsis is a self-hosted video studio in the spirit of Higgsfield. You pick a model, set a few controls that matter,
> L22: and the take lands in your library. You never wire a node graph. Open models such as Wan 2.2, LTX-2.5 and FLUX.2 kl
> L82: A local or RunPod model is a ComfyUI workflow in API format plus a short `.map.yaml` that names the node inputs the

## 星数曲线

```mermaid
xychart-beta
    title "sanchezrobertodev/opsis 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-12-07", "2026-12-10", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 16
    line [3, 4, 10, 11, 12, 13, 14, 15, 15]
```

2026-11-14 3 → 2027-01-01 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `68f49dda4a66` · [字段定义](../../DATASET.md)*
