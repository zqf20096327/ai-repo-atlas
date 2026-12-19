# Krocean/XLHTML-BD

⭐ 20 · PowerShell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Krocean/XLHTML-BD) · 个人维护

**AI 技能：把 HTML 嵌入 Excel 工作表并与单元格双向绑定**

以 agent skill / Claude Code 插件形式分发的工具：将 HTML 页面嵌入 .xlsm 工作簿，在 Excel 桌面版工作表上直接运行（WebView2/Edge 引擎），并与单元格双向绑定——改单元格页面即时更新，页面滑块、输入框、按钮会写回单元格并触发公式重算，支持 Excel 表格同步为页面表格/图表、行选择联动与调用目标求解。要求 Windows 与桌面版 Excel 制作；Mac 上以浏览器打开（单向），网页版/手机仅显示静态图。也可不经 AI，用 html2xl.cmd 拖放生成。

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

- 单元格→页面与页面→单元格的双向绑定（含公式重算、data-xl 属性与 xl.get/set API）
- 产物为单个 .xlsm 文件，接收方无需安装服务器、加载项或账户
- 支持 Claude Code、Codex、Gemini CLI 三种 AI 安装途径与无 AI 拖放路径
- 附带 177 项自动化测试与已确认/未确认行为清单

## 适用场景

- 让 AI 根据业绩表格生成可交互的 Excel 仪表板
- 在 Excel 报告中嵌入滑块驱动的销售模拟器
- 把已有 HTML 页面打包成随 .xlsm 分发的交互界面

## 场景标签

 · 领域:办公工具/数据可视化

## 证据(README 行号)

> L16: HTML 페이지를 엑셀 통합 문서(`.xlsm`) 안에 넣습니다. 뷰어를 따로 띄우는 것이 아니라 **시트 위 그 자리에서** 페이지가 돌아가고, 셀과 양방향으로 연결됩니다.
> L17: AI(Claude Code·Codex·Gemini CLI)에게 "이 엑셀 표로 눌러 보는 대시보드 만들어 줘"라고 말하면 `.xlsm` 이 나옵니다. AI 없이 HTML 을 `html2xl.cmd` 에 끌어
> L33: 만들 때는 **Windows 와 Excel(데스크톱 앱)** 이 필요합니다. 아래 방법 중 하나만 하면 됩니다.

## 星数曲线

```mermaid
xychart-beta
    title "Krocean/XLHTML-BD 星数(近 8 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 21
    line [5, 12, 13, 15, 16, 18, 20, 20]
```

2026-12-06 5 → 2026-12-19 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `729ac348b9e8` · [字段定义](../../DATASET.md)*
