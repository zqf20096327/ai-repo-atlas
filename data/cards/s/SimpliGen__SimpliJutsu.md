# SimpliGen/SimpliJutsu

⭐ 42 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/SimpliGen/SimpliJutsu) · [官网](https://simplijutsu.com) · 组织维护

**ComfyUI 本地视频换人/换物/重绘/运动迁移工具**

以 ComfyUI 自定义节点形式运行的本地视频编辑工具，提供四张卡片式工作流：换人、换物、片段重绘与运动迁移，输出仍为本地渲染。既可通过 /simplijutsu 页面（studio）一键安装模型并排队工作流，也可将节点接入自建图。运行依赖 ComfyUI v0.42+ 与 GPU（最低 12 GB VRAM、48 GB 内存），模型下载约 40-58 GB，不做任何数据上传。Apache 2.0 许可，README 附人物肖像使用同意声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类视频编辑卡片：换人、换物、片段重绘、运动迁移
- studio 页面一键安装模型，节点可接入自定义 ComfyUI 图
- 100% 本地运行，唯一网络使用是用户自己发起的模型下载
- 长片段以场景链方式运行，流式上传最高 8 GB

## 适用场景

- 把视频中的某个人替换成另一人
- 保留镜头运动将片段重绘为某种画风
- 用一段动作视频让静态图片动起来
- 在本地 GPU 上离线处理视频而不上传素材

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  Swap people and things, restyle a clip, or bring a picture to life. Open source, and it runs on your own GPU inside
> L49: |Model|MiniMax H3|MiniMax H3|LTX 2.3 with Qwen Image 2.1|MiniMax H3 with the Motion Transfer LoRA|
> L63:  Drop a clip. Trim it to the part you want.

## 星数曲线

```mermaid
xychart-beta
    title "SimpliGen/SimpliJutsu 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 43
    line [32, 37, 42, 42]
```

2026-12-30 32 → 2027-01-02 42（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c3f7518ceef7` · [字段定义](../../DATASET.md)*
