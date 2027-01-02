# StartLuxLabs/StartLux-Prism

⭐ 510 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/StartLuxLabs/StartLux-Prism) · [官网](https://huggingface.co/startlux-models) · 组织维护

**面向 StartLux-Decision 模型的 NVIDIA GPU 精确推理服务引擎**

以 GGUF 文件直接加载 StartLux-Decision v1/v1.1（4B/9B/27B）模型，通过 /v1/systemone HTTP 接口对结构化问题输出校准概率（choice/noul/score 类型），支持 int8 与 W4A8 精度、每请求最多 8 张图片、AutoThink 思考模式与 none_probability。仅支持 Linux 与 Ampere 及更新的 NVIDIA GPU，CUDA 内核在首次启动时编译；服务本身无鉴权，需自行加访问控制。模型权重许可为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读取已发布的 GGUF 文件（Q8_0 跑 int8、Q4_K_M 跑 W4A8），无转换步骤
- int8 GEMM 在 int32 中精确求和，结果与批处理组合和 GPU 数量无关、逐位一致
- 支持数据并行与张量并行（--tp 2/4），请求级多问题一次前向完成
- 支持 AutoThink 思考解码、none_probability、allow_none 与图片输入

## 适用场景

- 对客服工单等文本做意图分类/分派并输出每类概率
- 对视频抽帧后在单请求内回答多个结构化问题
- 在 H200/RTX 5090/A800 上部署确定性可复现的决策推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4: GPUs.** StartLux-Prism serves StartLux-Decision v1 and v1.1 AutoThink (4B, 9B, 27B) straight from their released GGU
> L51: |GPU|NVIDIA, Ampere or newer (sm_80 and later); see Supported models and GPUs|
> L187: Endpoints: `POST /v1/systemone` (also `/v1/decisions`), `GET /v1/models`, `GET /health` and `GET /stats`.

## 星数曲线

```mermaid
xychart-beta
    title "StartLuxLabs/StartLux-Prism 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 486 --> 570
    line [562, 563, 520, 519, 493, 495, 494, 496, 503, 506, 509, 510, 510]
```

2026-12-03 562 → 2027-01-02 510（-52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cc096ec3077c` · [字段定义](../../DATASET.md)*
