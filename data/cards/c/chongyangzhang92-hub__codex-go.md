# chongyangzhang92-hub/codex-go

⭐ 179 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/chongyangzhang92-hub/codex-go) · [官网](https://solnext.app/) · 个人维护 · 中文 README

**在 Android 手机上运行 Codex CLI 与虚拟屏的 AI agent 工具**

codex go 是一个 Android ARM64 应用，在手机上运行 Codex CLI 与多个隔离虚拟屏，让 AI agent 操作应用（购物比价、对话协商、语音开应用等），用户同时可正常使用手机。通过 CC Switch 选择托管模型或自接 provider 端点，无需 ChatGPT 登录。提供屏幕共享问答（Skydive）、圈搜识别、票据导入导出 CSV、17 工具个人助手、相机翻译等。支持 Android 10–17、免 root，安装于官方构建之上；也可在手机上从打包源码构建预览 APK。项目声明独立构建、与 OpenAI 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在兼容设备上最多运行 4 个虚拟屏并行执行任务
- 通过 CC Switch 接 DeepSeek/OpenAI/Claude/Gemini/OpenRouter 或兼容端点
- APK 内置源码与脚本，可在手机上构建预览 APK
- 提供 /screens /status /hub /recall 等任务管理命令与语音控制

## 适用场景

- 让 agent 在淘宝/京东并行比价并标记二手显卡
- 语音打开抖音等应用
- 导入报销票据去重并导出带来源的 CSV
- 旅行中翻译对话或拍照译菜单

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Let Codex use your Android apps while you keep using your phone.** Run Codex CLI and virtual screens right on your
> L126: Dot is built into codex go for follow-ups, daily tasks, goal breakdowns, meeting preparation and scheduled check-i
> L99: 2. **Choose a model.** Sign in and select a hosted model or connect your own provider in CC Switch.

## 星数曲线

```mermaid
xychart-beta
    title "chongyangzhang92-hub/codex-go 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 133 --> 178
    line [136, 137, 141, 150, 151, 152, 157, 161, 164, 169, 174, 175, 175]
```

2026-12-18 136 → 2027-01-02 175（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d78d398f4758` · [字段定义](../../DATASET.md)*
