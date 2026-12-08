# budtmo/docker-android

⭐ 16,258 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/budtmo/docker-android) · 个人维护

**Docker 内运行 Android 模拟器的镜像，供开发测试用**

Docker-Android 是一个用于 Android 应用开发与测试的 Docker 镜像：提供多种设备型号与皮肤的模拟器、noVNC 网页查看、日志 Web 分享、adb connect 容器外控制，可构建 Android 项目并运行 Appium/Espresso 等测试。镜像按 Android 版本（11-14）与用途（开发/类生产）分标签发布，另有 Genymotion 版与 MCP 版。支持 KVM 虚拟化、NVIDIA/AMD/Intel GPU、WSL2 加速与数据卷持久化；含 beta 版 MCP-Server、Appium MCP 与 AI-Agent（AI-Agent 为主办者赞助制 Pro 版功能）。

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

- 提供多设备型号模拟器镜像（Android 11-14，开发/类生产两类）
- 支持 noVNC 网页查看容器内画面与 adb connect 外部控制
- 支持 http docker-android MCP-Server 与 Appium MCP（beta）
- 可配置 NVIDIA/AMD/Intel GPU 与 WSL2 KVM 加速

## 适用场景

- 在容器里运行 Android 模拟器做 App 原生/Web/混合应用测试
- 用 Appium 跑 UI 自动化测试
- 在 Jenkins 流水线中部署模拟器
- 上云部署到 Azure/AWS/GCP

## 场景标签

 · 领域:开发工具/移动测试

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2d8a98f23e72` · [字段定义](../../DATASET.md)*
