# OneChirpZ/BoltScribe

⭐ 13 · Rust · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/OneChirpZ/BoltScribe) · 个人维护 · 中文 README

**macOS/Windows 全局热键语音输入工具：录音转写+AI 润色+粘贴**

基于 Tauri 的桌面听写应用，驻留菜单栏/系统托盘；按全局热键开始/结束录音，实时转写并将文本粘贴到当前应用。转写依赖火山引擎 ASR 凭据；可选启用 OpenAI 兼容模型做文本润色（标点、措辞、术语），支持个人词典、纠错规则与多模型竞赛。提供可搜索的本地历史、输入统计、失败重试与数据保留控制。macOS 需授予麦克风与辅助功能权限；许可为 CC BY-NC 4.0，禁止商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局热键语音输入，转写结果自动粘贴到当前应用
- 可选 AI 文本润色：OpenAI 兼容模型+词典+纠错规则+多模型竞赛
- macOS Beta 自学习：从用户编辑中学习拼写偏好与常见误识别
- 本地历史/录音/统计存储，可自选数据目录与保留期限

## 适用场景

- 在任意应用中用热键口述输入文本
- 配置个人词典与规则修正专业术语转写
- 需要保留听写历史与用量统计以回顾和重试

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L19: BoltScribe turns speech into ready-to-use text from anywhere on your desktop. Press a global hotkey to begin, press
> L36: - **Optional text cleanup:** improve punctuation, phrasing, and terminology with configurable AI models, personal d
> L58: - Volcengine ASR credentials for transcription.

## 星数曲线

```mermaid
xychart-beta
    title "OneChirpZ/BoltScribe 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9ef976effab0` · [字段定义](../../DATASET.md)*
