# budtmo/docker-android

⭐ 16,272 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/budtmo/docker-android) · 个人维护

**让开发者在 Docker 中运行 Android 模拟器并测试应用**

Docker-Android 是一个面向 Android 应用开发与测试的 Docker 镜像，提供多种设备型号与皮肤的模拟器、noVNC 网页查看容器内部、日志共享 Web-UI、adb connect 外部控制、项目构建与 Appium/Espresso 等测试框架集成。支持 Jenkins 集成与部署到 AWS/Azure/GCP 云。beta 版的 MCP-Server 与 AI-Agent 功能可通过本地 LLM（Ollama/vLLM）以自然语言控制模拟器；AI-Agent 仅在基于赞助的 Pro 版提供，且镜像仅在 Ubuntu 宿主下运行、需宿主支持虚拟化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.4 天,年发版 10,54 位贡献者
- 涨星:近 1 天 **+8**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:WINDOWS / ANDROID · 协议:MCP / OLLAMA

## 能力要点

- 多设备型号/Android 版本的模拟器镜像，含 Production-like（Play Store）版本
- noVNC 网页查看容器内画面、日志共享 Web-UI、adb connect 外部控制
- MCP-Server 与 AI-Agent（beta），支持 Ollama/vLLM 本地 LLM 控制模拟器
- 支持 NVIDIA/AMD/Intel GPU 加速与 WSL2 硬件加速

## 适用场景

- 在容器里跑 Appium/Espresso 做安卓 UI 测试
- 用自然语言让 AI Agent 操作 Android 模拟器
- 在 Jenkins CI 中构建 Android 项目并执行测试
- 把模拟器部署到 AWS/Azure/GCP 云环境

## 场景标签

 · 领域:移动开发/测试基础设施

## 证据(README 行号)

> L3: Docker-Android is a docker image built to be used for everything related to Android. It can be used for Application 
> L27: 8. It support (http) docker-android MCP-Server (beta-version)
> L29: 10. It support AI-Agent (beta-version) - supported local-LLM server: Ollama, VLLM
> L205: |AI-Agent|No|Yes|Currently supported local-LLM server: Ollama, VLLM, It can also control emulator via REST-API|

## 星数曲线

```mermaid
xychart-beta
    title "budtmo/docker-android 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 16091 --> 16273
    line [16106, 16113, 16119, 16125, 16128, 16135, 16139, 16146, 16153, 16162, 16167, 16178, 16185, 16187, 16198, 16204, 16203, 16204, 16207, 16210, 16217, 16232, 16237, 16239, 16243, 16258, 16258]
```

2026-11-08 16,106 → 2026-12-08 16,258（+152）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `034ccf2a593d` · [字段定义](../../DATASET.md)*
