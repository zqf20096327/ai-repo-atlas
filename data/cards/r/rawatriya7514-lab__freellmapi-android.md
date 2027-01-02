# rawatriya7514-lab/freellmapi-android

⭐ 6 · Java · MIT · 推送 2026-12-14 · [GitHub](https://github.com/rawatriya7514-lab/freellmapi-android) · [官网](https://rawatriya7514-lab.github.io/freellmapi-android/) · 个人维护

**把 FreeLLMAPI 网关打包成 Android APK，手机本地跑 OpenAI 兼容 API**

非官方打包项目：将开源 FreeLLMAPI 服务器（含 Node.js 24 运行时、SQLite 数据库与 React 管理面板）封装为独立 Android APK，首次启动解压约 2,700 个文件后在 127.0.0.1:3001 启动服务。聚合上游目录的免费额度 provider，经统一 /v1 端点提供模型目录、密钥加密存储、用量追踪、Playground、智能路由与限流自动切换。仅支持 arm64-v8a 与 Android 7.0+，服务器仅绑定本机回环地址，应用进程被划掉即停止服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APK 内置 Node.js 24 运行时与完整 dashboard，无需 Termux/PC/Docker/root
- 聚合上游目录约 87 个免费 provider、1,313 个模型端点，OpenAI 兼容 /v1
- 智能路由与限流自动切换，provider 密钥在设备端加密存储
- 同机任意应用可通过 127.0.0.1:3001/v1 接入

## 适用场景

- 在 Android 手机上自托管 LLM API 网关给本机应用调用
- 给 Cursor、SillyTavern 等工具配置本地 OpenAI 兼容端点
- 没有 PC 或 Docker 主机时运行带 dashboard 的 API 服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: This is **FreeLLMAPI packaged as a standalone Android app**. The APK contains a
> L29: > FreeLLMAPI aggregates free tiers from dozens of providers behind one
> L31: > providers** and **1,313 free model endpoints**, with smart routing and

## 星数曲线

```mermaid
xychart-beta
    title "rawatriya7514-lab/freellmapi-android 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-25 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8181ace14253` · [字段定义](../../DATASET.md)*
