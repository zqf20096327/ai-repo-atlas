# Dekasiy/SillyTavern-LoreCacheFix

⭐ 6 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Dekasiy/SillyTavern-LoreCacheFix) · 个人维护

**SillyTavern 扩展：稳定 lorebook 顺序以复用本地模型提示缓存**

一个 SillyTavern 扩展，针对 lorebook（World Info）条目导致本地后端整段重读提示的问题：将同 Order 值的条目固定按 UID 排序，并可让被触发条目在提示中多保留若干条消息（默认 20），使 KoboldCpp 等支持提示缓存的后端能复用已读内容。不修改 lorebook 文件，仅调整每次生成的条目副本，无网络请求。安装方式为在 SillyTavern 扩展面板内粘贴仓库地址；效果依赖条目顺序确会变动，否则无差异。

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

- 固定 lorebook 条目顺序（同 Order 按 UID 输出）
- 可延长触发条目在提示中的留存（默认 20 条消息）
- 作者给出脚本化聊天对比数据：一次测试中 14.6s 提示读取降至 0.8s
- 不修改 lorebook 文件、不发出网络请求

## 适用场景

- 本地跑 KoboldCpp 玩角色扮演时减少每次回复的重读等待
- 多个 lorebook 条目互相触发导致顺序漂移的对话
- 长聊天中提示处理时间明显变慢的场景

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Lorebook entries can make a local model reread the whole chat before it answers. This SillyTavern extension keeps th
> L25: Your lorebook files are never edited. The extension adjusts copies of the entries for each generation.

## 星数曲线

```mermaid
xychart-beta
    title "Dekasiy/SillyTavern-LoreCacheFix 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-21 4 → 2027-01-01 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `994e296cc2ce` · [字段定义](../../DATASET.md)*
