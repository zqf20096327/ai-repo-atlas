# Rabah-boucenna/safepasta

⭐ 8 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Rabah-boucenna/safepasta) · [官网](https://rabah-boucenna.github.io/safepasta/) · 个人维护

**粘贴到 AI 前脱敏文本与截图的隐私工具**

SafePasta 在剪贴板层拦截敏感信息：复制错误日志、配置文件或截图后按快捷键，密钥与个人数据替换为占位符，AI 回答后一键还原真实值，全程离线、无网络请求。覆盖 25+ 服务的 API key、JWT、多国身份证号等；截图用不透明色块而非可被还原的模糊。提供 Windows 免安装程序、VS Code 扩展、npm 命令行与可离线的网页版，并为 AI coding agents 提供 skill。README 自述对无上下文线索的密钥与姓名地址仍会漏检。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 剪贴板层脱敏，适配任何聊天应用与命令行 AI（cloak/restore 管道）
- 截图检测并覆盖敏感内容，使用不可还原色块
- 识别 25+ 服务的密钥、JWT 及多国身份证件号，支持自定义词表与正则
- 提供 Windows 程序、VS Code 扩展、CLI 与 AI agent skill 多种形态

## 适用场景

- 粘贴含密钥的错误日志或配置文件给 ChatGPT/Claude 前先脱敏
- 发送截图前遮盖其中的凭据与个人信息
- 让 Claude Code/Cursor 等 agent 读写文件前先替换敏感值
- 在脚本中检测文件是否含敏感信息（safepasta check）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Paste anything into AI safely.** SafePasta hides secrets and personal data in text *and screenshots* before you pa
> L13: - **Nothing leaves your computer.** No account, no network requests, no dependencies.
> L42: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "Rabah-boucenna/safepasta 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-24 6 → 2027-01-01 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1fbaa5acfb1c` · [字段定义](../../DATASET.md)*
