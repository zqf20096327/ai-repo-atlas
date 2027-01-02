# senyixin/epd-quota-studio

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/senyixin/epd-quota-studio) · 个人维护 · 中文 README

**把 4.2 寸墨水屏变成 Windows 桌面 AI 额度监控与安全守护中枢**

以 Python 编写的 Windows 桌面应用，将 4.2 寸三色 BLE 墨水屏用于显示 Antigravity 与 Codex 双端 AI 额度倒计时，并通过企业微信机器人推送任务完成与额度重置通知。其余功能包括：蓝牙 RSSI 距离感应锁屏、USB 禁写与防勒索监控、玻璃悬浮球截图问 AI、本地文档离线 RAG、1,024 项成就系统、SSD S.M.A.R.T. 与功耗监测。需 Windows 10/11 64 位，经 git clone 与 pip 安装运行，可选打包为单文件 exe。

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

- Antigravity + Codex 双端 5h/7d 额度监控与企微双通道通知
- 蓝牙 RSSI 5 米近场感应锁屏与多层物理防盗（蜜罐/USB 禁写/抓拍）
- 本地 SQLite 语义索引的离线文档 RAG，企微远程查文档
- 防勒索监控、NVMe S.M.A.R.T. 健康读取、蓝屏 dmp 解析等硬件守护

## 适用场景

- 监控 AI 编程订阅的额度消耗与重置时间
- 离座时自动锁屏并防止陌生 U 盘读写
- 出差时通过企业微信远程查本机文档与截屏
- 追踪电脑硬盘健康与月度电费

## 场景标签

`RAG` `文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: > 把桌上的一块 **4.2 寸黑白红三色电子墨水屏（BLE）** 升级为集 **AI 双端额度监控 · 4K 动态壁纸蓝牙锁屏 · 企微双向远控 · 桌面玻璃悬浮球 · 本地文档 RAG · 1,024 成就系统 · 底层硬件与安
> L41: - **X112 核心文件夹防勒索保护**：原生 `ReadDirectoryChangesW` 监控核心目录，15 秒内批量删改超过阈值或出现勒索后缀秒报；支持企微回复 **`确认高危`** 静音 1 小时（`恢复防勒索` 提前
> L76: ### 4. （可选）打包独立单文件绿色便携版 `.exe`

## 星数曲线

```mermaid
xychart-beta
    title "senyixin/epd-quota-studio 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f5f408716f8f` · [字段定义](../../DATASET.md)*
