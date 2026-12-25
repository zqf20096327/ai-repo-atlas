# rohitrppatil9188/FlowPilot

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/rohitrppatil9188/FlowPilot) · 个人维护

**Windows 自然语言桌面控制助手：语音/输入驱动本机操作**

面向 Windows 10/11 的桌面代理：按 Ctrl+Alt+Space 唤起，通过打字或语音下达自然语言指令，控制亮度音量、Wi-Fi/蓝牙、应用窗口、文件夹复制与浏览器操作。实现分三条通道：本地 Windows API 直接执行日常命令（无需 AI 与 API key）；Playwright 控制本机 Chrome/Edge；智能应用通道用 UI Automation 与 Windows OCR 读取屏幕控件生成编号菜单，由 Jev 选择单一 ID，禁止生成 shell 命令或点击任意坐标。API key 经 Windows DPAPI 本地加密，零遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地命令通道无需 AI 与 API key 即可运行
- UI Automation + Windows OCR 读取屏幕控件，Jev 只能选编号 ID
- API key 经 Windows DPAPI 本地加密，零遥测无中间服务器
- 密码框、UAC、系统目录等安全边界硬性拦截

## 适用场景

- 用自然语言控制笔记本亮度、音量、Wi-Fi、蓝牙
- 通过语音或打字打开应用、文件夹并复制文件
- 让助手在浏览器与桌面应用中执行点击和输入操作

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L42: - **Fast Local Lane:** Everyday Windows commands (`brightness`, `sound`, `open app/folder`, `copy folder`, `maximiz
> L44: - **Smart App Lane (Jev + Vision):** Uses **Microsoft UI Automation (UIA)** and built-in **Microsoft Windows OCR** 

## 星数曲线

```mermaid
xychart-beta
    title "rohitrppatil9188/FlowPilot 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-22", "2026-12-25"]
    y-axis "stars" 6 --> 13
    line [7, 11, 12, 12]
```

2026-12-12 7 → 2026-12-25 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d0c072f07190` · [字段定义](../../DATASET.md)*
