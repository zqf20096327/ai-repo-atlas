# winlin926/dsh-carry

⭐ 26 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/winlin926/dsh-carry) · [官网](https://awesome-dsh-plugin.com/p/winlin926/dsh-carry/) · 个人维护 · 中文 README

**DSH 远程控制插件：手机扫码访问官方 Web 界面**

DeepSeek Harness 的远程控制插件，安装到桌面端或通过 dsh CLI 添加后，手机用浏览器或 Android 应用扫码配对即可访问 DSH 会话：阅读流式回复、批准工具调用、预览下载工作区文件、远程添加工作区。支持同 Wi-Fi 直连与远程访问（Tailscale Funnel/Cloudflare Tunnel/自定义域名/自建 relay），内置电脑防休眠与手机亮屏开关、设备吊销与指纹核对。要求 DSH 0.2.2-rc.1 及以上与对应 Node.js 版本，Android 端需 8.0+。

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

- 扫码配对后手机可批准工具调用、预览文件、接收通知
- 远程访问支持 Tailscale Funnel、Cloudflare Tunnel、自定义域名与自建 relay
- 双端防休眠：电脑 keep-awake 与手机亮屏独立开关
- 桌面端插件安装与 dsh CLI 安装两种途径

## 适用场景

- 离开电脑时用手机继续跟进 AI 会话并批准工具调用
- 跨网络（蜂窝数据）远程访问家里/公司电脑上的 DSH
- 在多台电脑间切换并集中管理配对设备

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  An open-source remote control plugin for DeepSeek Harness (DSH) — continue sessions, approve tool calls, and previe
> L57: Tools and workspace files still run inside DSH on your computer—keep your computer online with DSH running.
> L75: Test over cellular data before leaving your desk. In **Remote Access**, click **Enable remote access** (prefers Tai

## 星数曲线

```mermaid
xychart-beta
    title "winlin926/dsh-carry 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 28
    line [3, 5, 16, 21, 25, 26, 26]
```

2026-11-29 3 → 2026-12-26 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f3d843b547de` · [字段定义](../../DATASET.md)*
