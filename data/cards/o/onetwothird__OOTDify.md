# onetwothird/OOTDify

⭐ 13 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/onetwothird/OOTDify) · 个人维护

**手机端 AI 穿搭助手：管理衣橱、生成搭配与虚拟试穿**

基于 Expo (React Native) 与 Flask 后端的移动端穿搭应用：拍照录入衣物并按类别/颜色/尺码/风格打标，服务端基于真实商品目录生成场合穿搭推荐与整套装造，提供五步虚拟试穿流程与兼容性评分。图像分析用 Ultralytics YOLO 做检测/姿态/分割；数据存于 Supabase（Auth/Postgres/私有存储桶），仅通过短时效签名 URL 访问。需要 Node 20+、Python 3.12、Supabase 项目并先执行 schema.sql；试穿模型未配置时显示诚实提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照录入衣物并多维度打标、搜索与筛选
- 服务端穿搭推荐与按场合/天气生成整套装
- YOLO 图像分析（检测/姿态/分割）+ 五步虚拟试穿流程
- 隐私优先：按用户隔离的私有存储桶与短时效签名 URL

## 适用场景

- 把衣橱数字化并按场合获取穿搭建议
- 在购买前对衣物做虚拟试穿预览
- 从衣橱与商品目录中组合并保存整套搭配

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: OOTDify is a mobile-first **AI fashion assistant** built with Expo (React Native)
> L17: - **AI styling** — image analysis (detection, pose, segmentation) and
> L22:  Save) with an honest "model not configured" state until a real VTON model is

## 星数曲线

```mermaid
xychart-beta
    title "onetwothird/OOTDify 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 12, 13, 13]
```

2026-12-19 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d2464dc3bd77` · [字段定义](../../DATASET.md)*
