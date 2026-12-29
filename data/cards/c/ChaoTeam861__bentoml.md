# ChaoTeam861/bentoml

⭐ 438 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ChaoTeam861/bentoml) · [官网](https://chaoteam861.github.io/bentoml/) · 组织维护

**面向后端工程师的 Python 模型服务与部署框架参考页**

本仓库是 BentoML（Python 模型服务框架）的 Windows 10/11 参考页面，以虚构用户访谈形式呈现日常用法：用 @bentoml.service 与 @bentoml.api 定义单文件服务，bentoml serve 本地迭代，bentoml new:service 生成项目布局，bentoml build 打包含模型引用与 Python 依赖的版本化 Bento，bentoml containerize 生成镜像。README 自述其维护者为开源贡献者，Windows 平台仅指读者环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 service.py 内定义服务类与 API 方法，支持 adaptive batching 配置
- bentoml build 打包模型引用与 Python 依赖为版本化 bundle
- bentoml containerize 生成容器镜像交付 CI
- bentoml serve 带 reload 标志的本地迭代运行

## 适用场景

- 把预测模型封装成 HTTP 服务供其他团队调用
- 为模型服务构建可复现的版本化交付物
- 本地迭代调试推理接口的 batching 参数

## 场景标签

`教程课程` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L1: Bentoml - Model Serving Framework for Windows 10/11
> L5:  Bentoml - python model serving, inference API, adaptive batching, multi-model deployment
> L61: Bentoml is an open source project maintained by its own contributors. Windows 10 and 11 are mentioned here as the r

## 星数曲线

```mermaid
xychart-beta
    title "ChaoTeam861/bentoml 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 24 --> 475
    line [61, 186, 257, 374, 438, 438]
```

2026-12-24 61 → 2026-12-29 438（+377）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `480b4632326c` · [字段定义](../../DATASET.md)*
