# cryndal-software/cryndal-browser

⭐ 11 · Kotlin · MPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/cryndal-software/cryndal-browser) · [官网](https://cryndal.xyz/browser) · 组织维护 · 中文 README

**Android 开源浏览器：内置 BYOK AI 助手与媒体下载**

基于 Kotlin 与 Jetpack Compose 重写的 Android 浏览器，复用系统 WebView 保持体积紧凑。功能涵盖广告与跟踪拦截、Media3 播放器、网页媒体嗅探与多连接下载、YouTube 流解析与设备端 MP4 合成、加密密码库、双语界面。AI 部分：用户自带 API key（本地存储）接入 72 个服务商，支持页面上下文问答、文件/图片附件与起始页 AI 搜索。安装走 GitHub Releases APK，或需 JDK 17/21 与 Android SDK 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK AI 助手支持 72 个服务商及自定义 OpenAI 兼容端点，密钥本地存储
- 网页媒体嗅探分类整理视频/图片/音频，YouTube 流设备端合成 MP4
- 内置广告与跟踪域名拦截器，带站点面板与逐站开关
- Android Keystore 加密密码库，支持生物识别锁定与加密备份

## 适用场景

- 在手机浏览器里直接向 AI 提问当前页面内容
- 浏览网页时嗅探并下载视频与音频资源
- 拦截广告与跟踪同时查看网络请求日志

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7:  A fast, privacy-first, open-source Android browser rebuilt in Kotlin &amp; Jetpack Compose.
> L69: - **Bring-Your-Own-Key (BYOK) AI Assistant**: Connect your own API keys (stored locally on your device) across **72

## 星数曲线

```mermaid
xychart-beta
    title "cryndal-software/cryndal-browser 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 12
    line [4, 6, 7, 9, 10, 11, 11]
```

2026-12-12 4 → 2027-01-02 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c8d72139732d` · [字段定义](../../DATASET.md)*
