# Hector-xue/ivyea-translate

⭐ 14 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Hector-xue/ivyea-translate) · [官网](https://translate.ivyea.com) · 个人维护 · 中文 README

**Windows/macOS 桌面 AI 翻译与外语写作工具**

基于 PySide6 的桌面翻译工具，提供三种入口：划词后 Ctrl+C+C 弹窗翻译、截图框选后本机 OCR 识别并分段翻译、以及把母语草稿按场景和语气生成外语邮件/消息并附回译核对。引擎可选免费在线服务、自配 OpenAI 兼容接口或本地 Hy-MT2 模型加 llama.cpp 离线翻译。Windows 提供安装版，macOS Apple Silicon 提供未签名 DMG Beta，暂无 Intel Mac、Linux 与移动端安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词、截图 OCR、反向写作三种翻译入口
- 本地 Hy-MT2 1.8B Q4 模型加 llama.cpp 离线翻译
- 自配 DeepSeek、OpenAI、OpenRouter、硅基流动等 OpenAI 兼容接口
- 免费引擎路径可能同时向 DeepL、Google、腾讯 TranSmart、必应发送原文

## 适用场景

- 阅读网页或文档时划词即得译文
- 翻译图片、扫描件和界面控件里的文字
- 把母语要点生成外语邮件并回译核对
- 处理不便外发的文本时切换本地离线翻译

## 场景标签

`OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **选中原文，连按两次复制。看完译文，留在刚才的窗口继续读。**
> L55: |我的大模型 `llm`|调用自己配置的 OpenAI 兼容接口。模型可用性和费用由所选服务决定。|
> L56: |本地模型 `local`|用已下载的 Hy-MT2 和 llama.cpp 在本机翻译。首次下载需要联网，速度取决于设备。|

## 星数曲线

```mermaid
xychart-beta
    title "Hector-xue/ivyea-translate 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-20", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [14, 13, 14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fe03d06b9734` · [字段定义](../../DATASET.md)*
