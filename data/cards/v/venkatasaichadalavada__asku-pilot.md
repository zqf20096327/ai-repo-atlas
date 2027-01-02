# venkatasaichadalavada/asku-pilot

⭐ 33 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/venkatasaichadalavada/asku-pilot) · [官网](https://www.rentuku.com/asku-pilot) · 个人维护

**macOS/Windows 桌面电脑使用助手：说话或打字，AI 代你操作电脑**

开源的桌面电脑使用助手，驻留屏幕顶部的小悬浮窗，接收语音或文字指令后代替用户打开应用、点击、输入、滚动并完成多步任务，全程屏幕可见。模型可选：内置下载的开源模型离线运行（按内存推荐 Ministral 3 3B 或 Qwen3-VL 4B），或填入自己的 API key 使用在线模型；部分基础操作无需模型即时完成。安全规则（发送/删除/付款前询问、Esc 停止）在代码中检查而非交给模型。以预编译安装包分发，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地开源模型离线运行，或用自带 API key 接入在线模型
- 内置安全规则在代码层检查：发送、删除、付款前先询问
- 『Show him once』演示一次任务即可保存为可复用路线
- 可接入 Hugging Face 任意 GGUF 视觉模型

## 适用场景

- 让 AI 替我填表单、发邮件、整理文件等重复操作
- 离线环境下用本地模型完成电脑操作任务
- 把每周重复的工作流程录制成路线自动执行
- 在购物网站按评分筛选商品并加入购物车待我确认

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Say it or type it, and Asku does it on your computer. A free, open source assistant that uses your computer for you
> L24: * **Your model.** Use your own API key, or a model that runs on your computer and needs no internet.
> L99: **On your computer.** Open Settings, Model and press Download. Asku Pilot runs open source models by itself: nothin

## 星数曲线

```mermaid
xychart-beta
    title "venkatasaichadalavada/asku-pilot 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 34
    line [16, 23, 26, 27, 33, 33]
```

2026-12-25 16 → 2027-01-02 33（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d3d382870dee` · [字段定义](../../DATASET.md)*
