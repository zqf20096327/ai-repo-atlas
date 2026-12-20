# dx2020z/ai-work-finder

⭐ 3 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/dx2020z/ai-work-finder) · 个人维护 · 中文 README

**本地档案册：记录你在各 AI 平台做过的项目在哪、现状如何**

运行于本地的项目档案应用（Node/Express + Vue 3，纯 JSON 文件存储）：通过只读扫描本机目录（识别 CLAUDE.md/AGENTS.md/.cursor 等痕迹）建立项目档案，提供平铺、按平台、按文件夹、按分组、时间线五种视图，并显示跨平台接力的时间线与间隔。特色机制是不调用 API：AI 按 AGENT_GUIDE.md 向 inbox/ 写 JSON，应用校验、合并、留档；信息分 facts/mine/story 三层，Agent 只能写 inbox/。仅监听 127.0.0.1，无云端同步。Windows 一键启动平台功能最完整，macOS/Linux 该功能降级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不靠 API：AI 向 inbox/ 投递 JSON，应用自动校验、合并、留档
- 五种视图（平铺/平台/文件夹/分组/时间线）与跨平台接力时间线
- facts/mine/story 三层分离，AI 只写 facts、只能写 inbox/
- 现状可信度标记与过期提示（stale 判定），私人备注不进 AI 索引

## 适用场景

- 找回「做过一个某脚本但忘了在哪个盘」的项目
- 记录一个项目由多个 AI 平台接力完成的经过
- 盘点哪些项目还在推进、哪些已经停了两个月
- 让 AI 干完活后顺手把项目录入本地档案

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L45: 这个工具的做法是反过来的：**不靠 API，让 AI 自己来投递，用文件系统当接口**。
> L46: AI 往 `inbox/` 写一个 JSON，应用自动校验、合并、留档。

## 星数曲线

```mermaid
xychart-beta
    title "dx2020z/ai-work-finder 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `221a7f4950d0` · [字段定义](../../DATASET.md)*
