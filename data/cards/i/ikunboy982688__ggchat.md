# ikunboy982688/ggchat

⭐ 36 · Kotlin · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/ikunboy982688/ggchat) · [官网](https://github.com/ikunboy982688/ggchat/releases/latest) · 个人维护 · 中文 README

**非官方开源 DeepSeek 安卓聊天客户端，用户自备 API Key**

用 Kotlin + Jetpack Compose 编写的安卓端 DeepSeek 聊天客户端，通过用户自备的 API Key 直连 api.deepseek.com。提供快速/专家两种模式对应官方两档模型、深度思考折叠展示、联网搜索与链接读取、图片/文档附件、语音输入/朗读/语音通话（VAD）、MCP 工具、公式与 Mermaid 渲染。会话、附件与设置仅存本机，无账号体系与统计上报。发布约 4 MB 的 APK，要求 Android 7.0+，也可自行用 Gradle 构建（JDK 17 + Android SDK 36）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 快速/专家双模式对应官方两档模型，深度思考过程可折叠、停止、继续
- 联网搜索与读链接由服务端工具完成，回答带来源引用
- 语音输入、TTS 朗读与带 VAD 端点检测的语音通话页
- 数据仅存本机：支持会话搜索与 .ggbak 导出/导入备份

## 适用场景

- 在安卓手机上用自己的 DeepSeek API Key 聊天
- 文档提问与图片视觉理解的移动端使用
- 需要语音输入/朗读与语音通话的对话场景

## 场景标签

`聊天机器人` `文档问答` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L9: **全网还原度最高的开源 DeepSeek 安卓客户端**（非官方）。
> L11: Kotlin + Jetpack Compose 实现；对话走 DeepSeek 公开的 API，**需要你自己的 API Key**。
> L24: - **走官方 API**：默认接 `api.deepseek.com`，用你自己的 Key 直连，模型能力、联网搜索、文件解析、语音合成全部来自官方服务 —— 所以**体验和原版基本相同**，不是本地模拟。

## 星数曲线

```mermaid
xychart-beta
    title "ikunboy982688/ggchat 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 9 --> 38
    line [11, 19, 22, 26, 28, 31, 33, 34, 35, 36]
```

2026-12-02 11 → 2026-12-15 36（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f39391cb9ff6` · [字段定义](../../DATASET.md)*
