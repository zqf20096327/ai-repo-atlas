# mehmeteminyayla/imagewarden

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mehmeteminyayla/imagewarden) · 个人维护

**diffusers 文生图模型的发布质量门控与自动回滚服务**

以 HTTP 服务形式托管 diffusers 文生图模型，并在模型新版本发布前做两阶段把关：先在 gate 阶段用 20 条固定提示词渲染候选版本，再进入至少 10 分钟的 probation，候选版本承接全部线上流量并在后台完成 40 条提示词评分。评分基于 SigLIP 2 提示词匹配度与 Laplacian 锐度，配合 bootstrap 校准的容差判断；命中错误率、延迟、质量、安全回归等条件时自动把流量切回 stable 版本。发布以 YAML 文件定义，使用 uv 安装、支持 Docker 部署，服务端含 NSFW 分类器与 Prometheus 指标。作者说明校准结果仅对其测量时的 GPU 与库版本有效。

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

- 两阶段发布流程：gate（20 条提示词）+ probation（≥10 分钟、60 条提示词评分）
- 六种自动回滚触发条件（errors/latency/quality/safety_regression/inconclusive/restart）加手动回滚
- 质量评分用 SigLIP 2 提示词匹配与 Laplacian 锐度，经 bootstrap 校准确定容差
- 每个输出图像先经过 NSFW 分类器，API 提供 Prometheus 指标与事件查询

## 适用场景

- 需要在不盯守的情况下更换线上文生图模型版本
- 部署前自动拦截画质或延迟退化的模型发布
- 为内部文生图服务提供带鉴权与队列的 HTTP 接口

## 场景标签

`图像生成` `推理引擎` `MLOps` · 领域:内容生成

## 证据(README 行号)

> L5: imagewarden serves a diffusers text-to-image model over HTTP and decides whether a new version of that model is good
> L26: Then comes probation. The candidate answers all live requests and works through 40 more prompts in the background. 

## 星数曲线

```mermaid
xychart-beta
    title "mehmeteminyayla/imagewarden 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `44d352db3f28` · [字段定义](../../DATASET.md)*
