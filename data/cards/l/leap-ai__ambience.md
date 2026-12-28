# leap-ai/ambience

⭐ 35 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/leap-ai/ambience) · [官网](https://www.tryleap.ai/docs/examples/github) · 组织维护

**Chrome 新标签页扩展：离线壁纸格言，可 BYOK 生成壁纸**

Manifest V3 的 Chrome 新标签页扩展：按本地时段与天气心情展示内置的 6 张 Leap 壁纸与 16 条格言，含 12/24 小时时钟、全天段问候语、一键换壁纸、常用网站列表（默认关闭）。离线零网络请求即可使用；可选填入用户自己的 Leap API key（BYOK），调用 Nano Banana 3 或 FLUX 3.1 Image 生成宽屏壁纸，扣费前先确认。零运行时依赖，克隆仓库后直接加载，无需构建步骤。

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

- 内置 6 张壁纸与 16 条格言，100% 离线零网络请求
- BYOK 模式调用 Nano Banana 3 / FLUX 3.1 Image 生成宽屏壁纸，扣费前确认
- 时段+天气（Clear/Sunny/Cloudy/Rain）匹配壁纸与自定义提示词
- topSites 权限按需授权/撤销，API key 仅存本地 chrome.storage

## 适用场景

- 把 Chrome 新标签页换成按时段变化的壁纸和格言
- 用自有 Leap API key 生成个性化宽屏壁纸
- 需要无构建步骤、离线可用的轻量扩展

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Replace your Chrome new tab page with calm wallpapers matched to your local time of day and weather mood, paired wit
> L5: Works **100% offline without an API key** from a built-in set of 6 Leap wallpapers and 16 quotes. No build step is r
> L27: - **Optional BYOK Leap generation:** Add your own key from app.tryleap.ai/go/api in **Settings** to generate widesc

## 星数曲线

```mermaid
xychart-beta
    title "leap-ai/ambience 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-12-26 35 → 2026-12-28 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3ac829396c94` · [字段定义](../../DATASET.md)*
