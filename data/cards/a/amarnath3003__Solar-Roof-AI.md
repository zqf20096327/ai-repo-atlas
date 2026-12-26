# amarnath3003/Solar-Roof-AI

⭐ 137 · TypeScript · 推送 2026-12-10 · [GitHub](https://github.com/amarnath3003/Solar-Roof-AI) · [官网](https://solar-roof-ai-frontend.vercel.app/) · 个人维护

**给屋主/设计者的屋顶光伏规划工作台：测绘、排布、估算产出与省钱**

基于 React/Vite/TypeScript 与 Leaflet 地图的交互式光伏规划工作台。用户输入地址或坐标，在卫星/街景/蓝图视图中描摹屋顶轮廓、标注排除区，可将截图发送至 FastAPI 检测服务生成屋顶边界；随后自动或手动排布光伏板并比较相对日照，估算年发电量、安装成本、回本周期与 20 年节省。设计结果保存在浏览器本地，可导出 PDF/SVG/GeoJSON。检测服务托管版用 OpenCV，自部署后端可加载 YOLO 分割模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屋顶描摹与 FastAPI 检测服务（OpenCV / 可选 YOLO 分割模型）
- 光伏板自动与手动排布，含 setback 与日照对比
- 年发电量、安装成本、回本与 20 年节省的可调参数估算
- 导出 PDF 估算单、SVG 蓝图与 GeoJSON 几何

## 适用场景

- 在安装光伏前估算自家屋顶可用面积与收益
- 对比不同面板型号与朝向的排布方案
- 向客户交付带蓝图与 20 年节省估算的报告

## 场景标签

 · 领域:新能源/规划工具

## 证据(README 行号)

> L33: |📐|**Roof and exclusions**|Trace or box the roof. Edit shapes, draw interior lines, and mark areas to keep clear.|
> L49: - **Detection** runs through the same-origin FastAPI endpoint on Vercel. The hosted service uses OpenCV. A separate

## 星数曲线

```mermaid
xychart-beta
    title "amarnath3003/Solar-Roof-AI 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 133 --> 138
    line [134, 135, 136, 137, 137]
```

2026-11-27 134 → 2026-12-26 137（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f47e0bceb94a` · [字段定义](../../DATASET.md)*
