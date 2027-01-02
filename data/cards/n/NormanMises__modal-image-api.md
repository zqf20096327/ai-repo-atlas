# NormanMises/modal-image-api

⭐ 14 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/NormanMises/modal-image-api) · 个人维护 · 中文 README

**在 Modal 上部署五个图像生成模型并提供 OpenAI 兼容 API**

一个部署模板项目：在 Modal 平台上运行五个文生图模型（Z-Image-Turbo、MiniMax H3-Image、KOOK Guanlan、KOOK Chenxing、WHITE MOSS），每个模型有独立 GPU 容器与推理依赖，共享同一 API 与权重缓存 Volume。对外暴露 OpenAI Images 格式的 /v1/images/generations 接口，返回 Base64 PNG，可直接用 OpenAI Python 客户端调用。部署方式为 pip 安装依赖后 modal deploy；空闲时 HTTP 服务缩容到零，首个容器需下载权重。README 给出各模型的采样参数、权重清单与新增模型的代码结构说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI Images 兼容接口：/v1/models 列出模型、/v1/images/generations 生成
- 五个模型各自独立 GPU 容器，共享权重缓存 Volume 与单一 API
- 新增模型只需按 ImageBackend/ModelWorker 结构添加目录并注册
- 结构化计时日志按 request_id 贯穿 API 与 GPU 容器

## 适用场景

- 在 Modal 上搭建自己的文生图 API 服务
- 用现有 OpenAI 兼容客户端调用自托管图像模型
- 为社区模型（MOSS-Image、H3-Image）配置 ComfyUI 工作流部署

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: This API runs five image models on Modal and accepts OpenAI Images requests.
> L6: Each model has its own GPU container and inference dependencies. All models share one API and one weight cache Volum

## 星数曲线

```mermaid
xychart-beta
    title "NormanMises/modal-image-api 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 15, 14, 14]
```

2026-12-14 10 → 2027-01-02 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c576e4df6659` · [字段定义](../../DATASET.md)*
