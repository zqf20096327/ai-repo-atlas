# AryaBandhu/jiwa

⭐ 139 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AryaBandhu/jiwa) · [官网](https://www.instagram.com/aru_code/) · 个人维护

**面向 Windows/Mac 用户的免手操作语音桌面助手**

基于 Electron 的桌面语音助手：用户用 Hindi、English 或 Hinglish 说 "Hey Jiwa" 唤醒，助手读取屏幕内容并执行打开应用、输入文字、滚动页面等操作，点击以模拟人手轨迹完成。AI 由用户自带 API key 接入，Gemini Live 为推荐配置，也支持 OpenAI、OpenRouter 等。Windows 提供安装包与便携版，Mac 支持 Apple Silicon，也可从源码构建（需 Node.js 22.13+）。免手模式下操作无需逐次确认，存在误操作风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Hindi/English/Hinglish 三语语音唤醒与指令
- 读取屏幕并按名称定位按钮、链接、搜索框后模拟点击
- 用户自带 API key，加密存于系统安全存储，本机不外泄（除调用所选 AI 提供商）
- 提供 Windows 安装包/便携版与 Apple Silicon dmg 下载

## 适用场景

- 双手被占用时语音控制电脑打开应用和输入内容
- 用 Hinglish 口语指令在 YouTube 等应用中完成搜索和播放
- 从浮动条用快捷键键入命令远程操控桌面

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control your desktop in **Hindi, English or Hinglish**. Ask Jiwa to open an app, type a note or scroll through a pag
> L40: 2. **Connect an AI.** Go to **Connections → Add API key**. Jiwa works best with **Gemini Live**: get a key from Goo


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6b093a6b91a9` · [字段定义](../../DATASET.md)*
