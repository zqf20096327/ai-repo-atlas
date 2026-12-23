# yunionio/cloudpods

⭐ 2,981 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/yunionio/cloudpods) · [官网](https://www.cloudpods.org) · 组织维护 · 中文 README

**多云统一管理平台，含 LLM 推理与 AI 应用管理**

用 Golang 开发的云原生统一多云/混合云平台：可管理本地 KVM/裸金属，并统一纳管多家公有云、私有云与本地资源，屏蔽底层云厂商差异并暴露一套 API。新增 AI Cloud 功能：部署与管理 LLM 推理实例（Ollama、vLLM、SGLang），提供 GPU 调度、模型库、模板镜像及 AI 容器应用的一站式部署。安装方式需参考文档按场景选择，README 未给出具体命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一纳管 16 家公有云、多家私有云及 KVM/vSphere/裸金属等本地资源
- AI Cloud：LLM 推理服务部署与 GPU 调度，支持 Ollama/vLLM/SGLang
- AI 应用管理：一键部署 Dify、ComfyUI 等容器应用
- 模型库支持多实例复用与离线分发

## 适用场景

- 把若干物理服务器虚拟化成私有云
- 混合云环境下统一查看多个公有云账户的资源
- 在私有云上部署和管理带 GPU 的 LLM 推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Cloudpods is a cloud-native open source unified multi/hybrid-cloud platform developed with Golang, i.e. Cloudpods i
> L14: Cloudpods also provides **AI Cloud**, a unified management platform for large language model (LLM) inference and AI

## 星数曲线

```mermaid
xychart-beta
    title "yunionio/cloudpods 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 2973 --> 2982
    line [2974, 2975, 2976, 2978, 2979, 2978, 2977, 2978, 2980, 2981, 2981]
```

2026-11-24 2,974 → 2026-12-23 2,981（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `295fe2c826ff` · [字段定义](../../DATASET.md)*
