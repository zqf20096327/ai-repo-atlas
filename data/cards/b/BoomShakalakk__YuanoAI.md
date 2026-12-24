# BoomShakalakk/YuanoAI

⭐ 3 · PowerShell · 推送 2026-12-23 · [GitHub](https://github.com/BoomShakalakk/YuanoAI) · 个人维护 · 中文 README

**Photoshop UXP 插件：用即梦/ChatGPT 账号在 PS 内改图扩图**

面向 Photoshop 用户的 UXP 插件，在 PS 面板内提供智能改图（局部选区或整图）、高清修复（2K-8K）、扩图、抠图、图标库置入、电商详情页切图与文件瘦身等功能。出图走即梦（Seedream 4.7-5.5）与 ChatGPT，通过本机登录账号消耗积分或订阅额度，无需申请 API Key；实际调用由本地 Node 助手进程执行即梦画布 CLI 与 Codex CLI。Windows/macOS 通用，从 Releases 下载安装包后运行一键安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 API Key，扫码登录即梦、登录 Codex CLI 即可使用账号内积分与订阅额度
- 支持即梦 4.7/5.0 Lite/5.0 Pro/5.5 四档模型，改图可按选区或整图
- 高清修复提供 HD 至 8K 四档与五档细节强度，扩图支持多种画幅比例
- 附带图标库（Haier/Iconify/iconfont）、详情页切图与文件瘦身等 PS 辅助功能

## 适用场景

- 在 Photoshop 内直接用提示词改图、扩图、抠图，不切换软件
- 电商详情页按参考线/固定高度/图层组批量切图
- 清理 PS 文件冗余图层与数据，给文件瘦身
- 无需开发者密钥，用已有即梦/ChatGPT 账号额度出图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 在 Photoshop 面板里直接用即梦（Seedream）和 ChatGPT 出图、扩图、抠图、切图、找图标、瘦身文件，不用来回切软件复制粘贴。Windows / macOS 通用（UXP 插件）。
> L103: 面板自己不算图，真正干活的是一个本地助手（Node 后台进程），它去调即梦和 Codex 的 CLI。两者靠一个文件夹对接 —— 这个文件夹就是「工作目录」：

## 星数曲线

```mermaid
xychart-beta
    title "BoomShakalakk/YuanoAI 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1b3bb4d8e823` · [字段定义](../../DATASET.md)*
