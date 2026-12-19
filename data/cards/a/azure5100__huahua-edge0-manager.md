# azure5100/huahua-edge0-manager

⭐ 3 · Kotlin · MIT · 推送 2026-12-04 · [GitHub](https://github.com/azure5100/huahua-edge0-manager) · 个人维护 · 中文 README

**Android 手机本地运行 Edge0 35B MoE 模型的管理器**

Android 原生应用，把 edge0-infer 作为子进程拉起，对外提供 OpenAI 兼容 API（默认端口 18080，Bearer 鉴权），并用 Compose 界面控制启停、参数、模型导入切换与日志。模型完全在手机 CPU 上运行、不联网上传；仅支持 Edge0 专用格式的 35B MoE 模型（约 20 GB），不支持标准 GGUF。Release 提供 APK（61.4 MB，需 arm64），源码可用 JDK 21 + Gradle 构建，jniLibs 内置上游推理 so。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键启停本地 LLM 服务并暴露 OpenAI 兼容 /v1/chat/completions 接口
- 从系统文件选择器导入 Edge0 专用格式模型，自动校验并复制到私有空间
- 参数调优（端口、Max Tokens、Context、Expert Slots、思考开关）永久生效
- App 内对话测试与 serve 实时日志查看

## 适用场景

- 在 arm64 Android 手机上离线跑大模型推理服务
- 手机开启局域网 API 后接入第三方客户端调用
- 需求数据不出机的本地部署场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: `huahua 管理器` 是一个 Android 应用，用来**管理跑在手机上的本地大模型服务**：
> L19: 它把 `edge0-infer` 作为子进程拉起（`serve`），对外提供 **OpenAI 兼容接口**，
> L22: > 当前适配模型：**Edge0 35B MoE**（约 20 GB，Edge0 专用格式）

## 星数曲线

```mermaid
xychart-beta
    title "azure5100/huahua-edge0-manager 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `f3d8074feee5` · [字段定义](../../DATASET.md)*
