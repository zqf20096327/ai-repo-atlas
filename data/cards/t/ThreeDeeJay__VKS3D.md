# ThreeDeeJay/VKS3D

⭐ 13 · C · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ThreeDeeJay/VKS3D) · [官网](https://airtable.com/appByPZJsOQSVGDID/shrAfMuGs1IOIEpRT?gtyDn=b%3AWzAsWyI3T05lYiIsNixbInNlbDNidUxBR0w1SHhiQXZ1Il0sImdGWUgwIl1d&uMgeK=recMg6WtuLtg9MUbS) · 个人维护

**给 Vulkan 应用透明注入 SBS 立体 3D 渲染的驱动**

实现 Vulkan 1.1 ICD 接口（Loader/ICD Interface Version 5）的驱动层：以 DLL 形式注册到 Vulkan Loader，拦截 vkCreateInstance/vkCreateRenderPass/vkCreateSwapchainKHR 等调用，启用 VK_KHR_multiview、修补顶点 SPIR-V 注入每眼裁剪空间偏移，将交换链宽度翻倍并在 present 时合成左右半屏 SBS 图像。通过环境变量配置分离度/汇聚度/换眼等参数，支持文件或 DebugView 日志诊断。提供 Windows 预编译包（install.bat 注册）与 CMake/VS2022 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需修改源码即可为任意 Vulkan 应用注入单 pass 立体渲染（multiview + SPIR-V 顶点着色器修补）
- 环境变量配置分离度/汇聚度/左右眼互换，附场景调参建议表
- 可选日志经环境变量启用，未设置时编译为 no-op、零运行时开销
- 支持 64/32 位 DLL，x86 版经 WOW6432Node 注册键自动加载

## 适用场景

- 在普通显示器上以 SBS 模式查看 Vulkan 游戏的立体画面
- 为裸眼 3D/立体显示器准备左右眼分离图像
- 不同场景类型下调节视差与汇聚参数

## 场景标签

 · 领域:图形/显示技术

## 证据(README 行号)

> L5: A **Vulkan 1.1 Installable Client Driver (ICD)** that transparently injects
> L6: Side-By-Side (SBS) stereoscopic 3D rendering into **any Vulkan application**
> L3: ## ℹ️ Skip the technical ReadMe below and go straight to the simplified description/download/instructions here: http

## 星数曲线

```mermaid
xychart-beta
    title "ThreeDeeJay/VKS3D 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-21", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-04 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aeafa2d1ba21` · [字段定义](../../DATASET.md)*
