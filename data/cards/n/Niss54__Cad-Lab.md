# Niss54/Cad-Lab

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Niss54/Cad-Lab) · [官网](https://cad-lab-gamma.vercel.app) · 个人维护

**离线 CAD 工作站：2D/3D 制图并内置 AI 参数化设计**

基于 Electron 的 Windows 桌面 CAD 应用与 Web 版（Vercel 托管），提供 AutoCAD 风格的空白画布 2D/3D 制图：动态输入 HUD、2D SVG 与 3D WebGL 同步分屏、DXF R2000 导入导出、10 层管理、参数化约束求解器（含 MUC 冲突定位）、图像矢量化（TRACE）与 DXF 可视化对比（DIFF）。核心逻辑抽为零依赖 TypeScript 包 cad-lab-core 经 npm 发布；本地构建时捆绑 Rust/C++ 原生模块，另提供可选的 FastAPI Python 后端。AI 部分包括 prompt 驱动的户型生成器 Web Studio（Google OAuth）与 `AI 3BHK 36x24` 参数化户型生成命令。限制：不读写 .dwg，安装包未签名。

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

- DXF R2000 完整往返读写（bulge/BLOCK/HATCH）与 PDF/SVG 绘图输出
- 2D 约束求解器带最小不可满足核（MUC）冲突隔离
- 客户端 PNG/JPG/WebP 户型图矢量化（TRACE）与跨 DXF 可视化对比
- 零依赖 TypeScript 引擎 cad-lab-core 经 npm 独立提供

## 适用场景

- 离线绘制建筑平面图并导出 DXF 与 PDF 图纸
- 将扫描的户型图图片矢量化为可编辑线条
- 用参数化约束生成 2BHK/3BHK 户型模板并出 BOM 表

## 场景标签

 · 领域:工程/建筑 CAD 工具

## 证据(README 行号)

> L5: Blank-canvas 2D/3D drafting with AutoCAD-style workflow, Dynamic Input HUD, live 2D + 3D split viewports, Hatch & Gr
> L128: - **AI Web Studio (`ui/src/stitch/`):** Prompt-driven 2D/3D floor-plan generator with Google OAuth 2.0, inline dou
> L139: |`CHECK` / `LIST` / `ID` / `DIST` / `AREA`|Drawing audit & measurement|`AI 3BHK 36x24`|Generate parametric floor p

## 星数曲线

```mermaid
xychart-beta
    title "Niss54/Cad-Lab 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5fe9e2d57f7a` · [字段定义](../../DATASET.md)*
