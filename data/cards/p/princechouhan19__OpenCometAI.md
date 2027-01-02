# princechouhan19/OpenCometAI

⭐ 36 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/princechouhan19/OpenCometAI) · [官网](https://opencomet.onrender.com) · 个人维护

**隐私优先的 Chrome 浏览器 AI agent，屏传前本地脱敏**

Chrome MV3 扩展形式的自主浏览器 agent，从任务描述驱动浏览器执行研究与操作。核心机制：人脸、凭据字段与文本 PII 在设备端离屏文档中被检测并脱敏后才发送给模型，模型收到脱敏截图、脱敏 DOM 与隐藏清单。支持三种可互换后端：本地多模态模型（WebGPU）、OpenAI 兼容网关自带密钥、Ollama 服务器。附带目标契约校验、动作指纹验证、标签组沙箱等可靠性机制与基准套件。限制：跨域 iframe DOM 文本不可扫描，未上架 Chrome 商店，需以未打包方式加载。为 ISRO Smart India Hackathon 2026 题目而构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层本地检测：MediaPipe 人脸、DOM 语义扫描、正则+校验和、可选 BERT NER
- 覆盖印度身份证件格式（Aadhaar/PAN/Voter ID/IFSC/UPI 等）的上下文门控识别
- fail-closed 隐私边界：管线异常时发送空白帧而非原始像素
- 目标契约与页面指纹校验的可靠性机制，附 OpenCometBench 基准套件

## 适用场景

- 让 AI agent 代为执行网页搜索与比价任务
- 需要屏幕内容不出设备的隐私敏感自动化
- 验证浏览器 agent 的 PII 脱敏覆盖情况

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: Open Comet is a Chrome extension that drives a browser from a task description
> L35: It runs with three interchangeable backends: a local multimodal model, any
> L41: - **Requirements:** Chrome 116+ (WebGPU recommended), Node 20+ for development

## 星数曲线

```mermaid
xychart-beta
    title "princechouhan19/OpenCometAI 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-03 35 → 2027-01-02 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `22af076e8b83` · [字段定义](../../DATASET.md)*
