# carlassmann/tilly

⭐ 68 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/carlassmann/tilly) · [官网](https://tilly.social) · 个人维护

**给想维系人际关系的人：离线优先的关系日记 PWA，带 AI 助手**

开源关系日记应用，以 React PWA 形式提供，解决'朋友提到的事久未跟进'这类问题，为每个人际关系提供独立空间。技术栈为 React + Astro + Hono，数据经浏览器端加密后通过 Jazz 同步，支持离线使用与实时协作，认证由 Clerk 处理。可选的 AI 助手（Tilly Chat/Assistant）把对话转为结构化记忆与提醒，是唯一需要联网的功能。可自托管到 Cloudflare Workers 或以 Node 服务器运行，提供 JSON 导出/导入；托管版 tilly.social 采用 30 天试用加 Plus 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线优先的客户端加密分布式存储（Jazz），实时协作
- AI 助手将对话整理为记忆与提醒（需 Cloudflare Workers AI）
- 完整 JSON 导出/导入，可迁移到自托管版本
- 推送通知、定时提醒与多设备登录

## 适用场景

- 记录朋友的重要事件并按时跟进提醒
- 在离线环境下维护个人关系日记
- 自托管一份属于自己的人际关系数据

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: Tilly is an open-source relationship journal that helps you stay connected with the people who matter most. Built as
> L64: **Offline-First**: All data syncs through Jazz and works offline. AI assistant is the only feature requiring an act
> L17: Your friend mentions their job interview. You care deeply. But weeks pass, and you realize you never asked how it w

## 星数曲线

```mermaid
xychart-beta
    title "carlassmann/tilly 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-01 68 → 2026-12-30 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5570d249ab44` · [字段定义](../../DATASET.md)*
