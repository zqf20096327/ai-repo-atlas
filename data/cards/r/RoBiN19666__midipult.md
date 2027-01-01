# RoBiN19666/midipult

⭐ 19 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/RoBiN19666/midipult) · 个人维护

**为已 root 的 Яндекс Станция Миди 提供本地 Web 控制面板**

运行在已 root 的 Яндекс Станция Миди 智能音箱本机上的本地 Web 面板，基于 lighttpd + Python CGI，前端为单个 index.html（纯 HTML/CSS/JS）。功能涵盖显示器与 LED 环动画编辑、播放器与多家音乐服务（Яндекс Музыка、Сбер Звук、YouTube Music、SoundCloud）、闹钟、定时场景、语音指令、VPN、备份与诊断。面板询问 /cgi-bin/caps.py 按硬件能力隐藏不支持的功能；兼容 Станция 2（部分功能）。提供 Windows 与 Android 客户端。项目由作者与 LLM agent 协作编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行：lighttpd 端口 8055 + Python CGI，界面为无框架的单页 HTML
- 按 device-tree/caps.py 检测硬件能力并隐藏不支持的功能卡片
- 多音乐源集成：Яндекс Музыка QR 登录、Сбер Звук、YouTube Music、SoundCloud、Spotify（实验性）
- 显示器 7 段编辑器、24 LED 环动画编辑器与 3D 设备模型预览

## 适用场景

- 控制已 root 音箱的显示、LED 环与音量
- 在音箱上播放多来源音乐并管理队列与歌词
- 设置闹钟与定时场景

## 场景标签

 · 领域:硬件/智能家居控制面板

## 证据(README 行号)

> L13: Локальная веб-панель для рутованной **Яндекс Станции Миди**: дисплей, LED-кольцо,
> L22: Работает на самой колонке: `lighttpd` на порту **8055** + CGI на Python.
> L46: |Станция 2 (YNDX-00051, Amlogic AXG)|`yandex,station-midi`|сеть, LLM, VPN, свои звуки, громкость, сценарии без коль

## 星数曲线

```mermaid
xychart-beta
    title "RoBiN19666/midipult 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-20", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-12-03 15 → 2027-01-01 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ac1c820d621d` · [字段定义](../../DATASET.md)*
