# earheart-hq/earheart

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/earheart-hq/earheart) · [官网](https://github.com/earheart-hq/earheart/releases/latest) · 个人维护

**热键语音输入工具：口述 prompt 粘贴到编码 agent**

Electron 桌面应用，按全局热键后语音输入，在设备本地用 NVIDIA Parakeet 转录、Granite 4.0 Micro 清理（去填充词、修正起头），再粘贴到当前聚焦的应用——终端里的 Claude Code、Codex、Cursor 聊天框或其他文本框。无需账号、遥测或 Python；支持 Clean/Verbatim/Polished 清理风格、技术词典、Always replace 规则、口述片段、可选 OpenAI 兼容 API 后端。可选向已安装的 Codex/Claude Code 发送任务（默认关闭）。支持 macOS、Windows、Linux。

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

- 本地转录（Parakeet）+ 本地清理（Granite 4.0 Micro），音频与文本不出机器
- 热键口述后直接粘贴到聚焦窗口，不抢焦点
- 技术词典与 Always replace 规则保证术语拼写
- 支持暂停续录、口述片段、按目的地格式化等设置项

## 适用场景

- 向 Claude Code / Codex / Cursor 口述长 prompt，省去打字
- 邮件、issue、笔记等任意文本框的通用语音听写
- 录入 pnpm、kubectl 等术语时保持拼写准确

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L44: want, press it again: your speech is transcribed on-device (NVIDIA Parakeet),
> L46: backtracking), and **pasted straight into whatever app has focus** — the
> L207:  telemetry, cloud requirement, or network hop.

## 星数曲线

```mermaid
xychart-beta
    title "earheart-hq/earheart 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-30 34 → 2026-12-07 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ed16ec23da2c` · [字段定义](../../DATASET.md)*
