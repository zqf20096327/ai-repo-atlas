# budtmo/docker-android

⭐ 16,351 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/budtmo/docker-android) · 个人维护

**容器化 Android 模拟器镜像，供开发测试与 AI-Agent 控制模拟器**

Docker-Android 是一个用于 Android 相关工作的 Docker 镜像，可用于应用开发与测试（native/web/hybrid），提供多机型模拟器、VNC 查看容器内部、Web-UI 日志共享、adb connect 外部控制、构建 Android 项目及运行 Appium/Espresso 等测试框架。beta 版提供 docker-android MCP-Server 与 Appium MCP，并以本地 LLM（Ollama/vLLM）驱动 AI-Agent 用自然语言控制模拟器。仅可在 Ubuntu 宿主下运行，需要宿主机支持虚拟化；另有赞助者专属的 pro 版本提供更多功能。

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

- 多设备型号模拟器与 noVNC/adb 远程控制
- 可构建 Android 项目并运行 Appium/Espresso 等测试
- 提供 docker-android MCP-Server 与 Appium MCP（beta）
- AI-Agent（beta）支持 Ollama/VLLM 本地 LLM 控制模拟器

## 适用场景

- 在容器里跑 Android 应用的开发与 UI 自动化测试
- 通过 Jenkins/云平台（AWS/Azure/GCP）部署模拟器
- 用自然语言对话控制 Android 模拟器操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Docker-Android is a docker image built to be used for everything related to Android. It can be used for Application 
> L21: 8. It support (http) docker-android MCP-Server (beta-version)
> L22: 9. It support Appium MCP
> L23: 10. It support AI-Agent (beta-version) - supported local-LLM server: Ollama, VLLM

## 星数曲线

```mermaid
xychart-beta
    title "budtmo/docker-android 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16190 --> 16363
    line [16204, 16207, 16210, 16217, 16232, 16237, 16239, 16243, 16258, 16272, 16283, 16285, 16289, 16292, 16293, 16301, 16313, 16314, 16319, 16321, 16326, 16331, 16337, 16343, 16346, 16349]
```

2026-11-28 16,204 → 2026-12-27 16,349（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `741464898b05` · [字段定义](../../DATASET.md)*
