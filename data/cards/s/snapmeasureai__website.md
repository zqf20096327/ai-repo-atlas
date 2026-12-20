# snapmeasureai/website

⭐ 22 · HTML · 推送 2026-12-15 · [GitHub](https://github.com/snapmeasureai/website) · [官网](https://snapmeasureai.com/) · 组织维护

**两张照片生成 100+ 人体尺寸与 3D 模型的商业 API**

SnapMeasureAI 提供基于两张普通手机照片的 3D 人体扫描服务：一次 API 调用约 5 秒返回 18 项标准尺寸、100+ 项可自定义尺寸、OBJ/glTF 格式 3D 人体模型、原始几何数据与基于自有尺码表的尺码推荐，平均误差 1.6 cm。面向 GLP-1 减重、制服工装、服装定制与健身平台等行业。集成方式为 REST API 与嵌入网页的拍摄 SDK，支持白标与自选 AWS 区域的专属部署；照片仅在内存中处理、不落盘存储。商业闭源服务，需联系获取 API 访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两张照片约 5 秒生成 100+ 人体尺寸与 3D 模型（OBJ/glTF）
- REST API 与网页端拍摄 SDK，支持白标与自选 AWS 区域专属部署
- 尺码推荐：将用户映射到客户自有尺码表
- 照片仅在内存中处理，不写入磁盘或日志

## 适用场景

- 服装电商远程量体并给出尺码推荐
- 减重/健身平台追踪用户体型变化
- 制服工装远程为穿着者确定尺码

## 场景标签

 · 领域:零售科技/计算机视觉

## 证据(README 行号)

> L5:  100+ body measurements and a 3D body model in about 5 seconds, inside your product.
> L20: Your users take a front and a side photo inside your product. One API call returns:
> L43: - **REST API**: two photos and a height in; measurements, a 3D model and sizes out. Developer docs →

## 星数曲线

```mermaid
xychart-beta
    title "snapmeasureai/website 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-21 22 → 2026-12-20 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `051db024aed3` · [字段定义](../../DATASET.md)*
