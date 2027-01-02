# Sincromisor/Sincromisor

⭐ 25 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Sincromisor/Sincromisor) · 组织维护

**自托管平台：化身3D角色直播或与AI角色语音对话**

Sincromisor 是一个可在本地服务器运行的服务基座：浏览器中用户可“成为”可爱的3D角色（把本人语音转为角色声音直播），或与角色进行语音对话。服务端需 x86_64 Linux 与 NVIDIA GPU（标准聊天配置 16GB 级 VRAM，同步模式 12GB 级），通过 git clone 源码并用 Docker Compose 一键启动，首次运行自动拉取模型与容器镜像。角色支持任意 VRM 1.0 模型；可选功能包括日英实时语音翻译、Passkey 用户管理、日志检索（VictoriaLogs）、多机负载分担，以及 OBS 浏览器源接入和命令行语音识别/合成工具 SincromisorCLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音对话与“成为角色”直播两种模式，全部可本地部署
- VRM 1.0 角色模型可自由替换，浏览器缓存不上传服务器
- Docker Compose 一键启动，首次运行自动构建镜像并下载模型
- 可选日英实时语音翻译（含口形同步与字幕）与 Passkey 多用户管理

## 适用场景

- 在家搭建一套可自托管的 AI 角色陪聊服务
- 直播时用自己的声音驱动可爱角色出镜
- 局域网内给家人提供带 Passkey 管理的多人语音对话
- 用 OBS 浏览器源叠加角色画面进行直播

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Webブラウザーで、かわいいキャラクターになっておしゃべりしたり、キャラクターと会話したりできます。
> L12: x86_64のLinuxサーバーと、NVIDIA GPU、CUDA 13対応ドライバー（580系以降）が必要です。
> L48: docker compose up

## 星数曲线

```mermaid
xychart-beta
    title "Sincromisor/Sincromisor 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-04 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e6caffcb7b58` · [字段定义](../../DATASET.md)*
