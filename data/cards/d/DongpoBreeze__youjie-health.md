# DongpoBreeze/youjie-health

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DongpoBreeze/youjie-health) · [官网](https://dongpobreeze.github.io/youjie-health/?demo=1) · 个人维护 · 中文 README

**本地优先健康记录工具，可选自带 Key 的 AI 估算总结**

一款本地优先（Local-first）、BYOK 的日常健康记录 Web/PWA 与 Android 应用，覆盖饮食、训练、睡眠与体重四类记录：饮食支持拍照+描述后台识别并以估算态入账、逐菜克数核对；训练支持模板与自重模式；睡眠体重含 BMI 与趋势统计；全部数据可 ZIP 导出恢复。AI 部分为可选：内置 OpenAI、Gemini、OpenRouter、硅基流动、智谱、阿里云百炼等预设并兼容任意 OpenAI 协议接口，用户自填 API Key，Key 存于独立安全存储且不入备份；不配置 AI 也能完整使用本地记录与统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 饮食拍照后台识别，估算克数可核对，原始 AI 快照与核对版本分开留存
- 内置 6 家服务商一键预设，兼容任意 OpenAI 协议接口，BYOK 无订阅
- 本地优先：Web 端存 IndexedDB 支持离线，原生端存本机目录，完整 ZIP 导出恢复
- AI Key 保存在 SecureStore/独立 IndexedDB，不进入健康备份

## 适用场景

- 无账号、无云端依赖地记录每日饮食训练睡眠体重
- 拍餐食照片让 AI 估算热量与克数后再人工核对
- 在 Web 与 Android 间通过 ZIP 备份迁移数据

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L15: - **BYOK 无订阅**：直连你自己配置的 AI 服务（内置 **OpenAI、Gemini、OpenRouter、硅基流动、智谱、阿里云百炼** 一键预设，兼容任意 OpenAI 协议接口），无内置中转域名、无中间加价；不配
> L17:  - **饮食**：支持「拍照 + 一句话描述 → 保存并后台识别」，识别后自动以估算态入账并保留原始 AI 快照，事后随时可点进核对克数；也支持「原地识别并核对」或纯手动记录。

## 星数曲线

```mermaid
xychart-beta
    title "DongpoBreeze/youjie-health 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-31 11 → 2027-01-01 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `630d894213a0` · [字段定义](../../DATASET.md)*
