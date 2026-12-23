<p align="left"><img alt="OSPTEK" src="../../images/logo.png" width="200" /></p>

<h1 align="center">OSPTEK 2″ AMOLED 显示屏 460×460（AM200MT460460FLS2）</h1>

<p align="center"><b>AMOLED 模组 · MIPI · CO5300</b></p>

<p align="center"><a href="./README_EN.md">English</a> | 简体中文 · <a href="../../README.md">规格族索引</a></p>

<p align="center">
  <img alt="Interface: MIPI" src="https://img.shields.io/badge/Interface-MIPI-27AE60?style=flat-square" />
  <img alt="Driver: CO5300" src="https://img.shields.io/badge/Driver-CO5300-E7352C?style=flat-square" />
</p>

<p align="center"><img alt="OSPTEK 2 寸 460×460 AMOLED 模组宣传图" src="./images/PNG-3.png" width="640" /></p>

## 目录

- [规格参数](#规格参数)
- [相关资料](#相关资料)
- [仓库结构](#仓库结构)
- [购买链接](#购买链接)
- [技术支持](#技术支持)

---

## 规格参数

| 项目 | 规格 |
| ---- | ---- |
| 尺寸 | 2 英寸 |
| 类型 | AMOLED |
| 分辨率 | 460×460 |
| 外形尺寸 | 38.50 x 39.20 x 2.28 mm |
| 有效显示区域 | 35.88 x 35.88 mm |
| 接口 | MIPI |
| 驱动 IC | CO5300 |
| 触摸驱动 | — |

> 完整外形尺寸、FPC 定义、供电与时序以产品规格书 / 驱动手册为准。

## 相关资料

| 分类 | 文件 |
| ---- | ---- |
| 规格文档 | [`CO_5300_Datasheet_V0_00_20230328_07edb82936.pdf`](./datasheets/CO_5300_Datasheet_V0_00_20230328_07edb82936.pdf) |
| 规格文档 | [`DS_CST_820_V1_2_e0543732ca.pdf`](./datasheets/DS_CST_820_V1_2_e0543732ca.pdf) |
| 规格文档 | [`AM200MT460460FLS2.pdf`](./datasheets/AM200MT460460FLS2.pdf) |
| CAD 图纸 | [`AM200MT460460FLS2.dwg`](./cad/AM200MT460460FLS2.dwg) |
| 转接板资料 | [`PNG-4.png`](./adapter/PNG-4.png) |
| 转接板资料 | [`2.0寸AMOLED转接板.step`](./adapter/2.0%E5%AF%B8AMOLED%E8%BD%AC%E6%8E%A5%E6%9D%BF.step) |
| 转接板资料 | [`ADP-AMOLED-200-MIPI-24P-V1.0.pdf`](./adapter/ADP-AMOLED-200-MIPI-24P-V1.0.pdf) |

## 仓库结构

```text
display-amoled-2inch-460x460/ # 仓库根（导航见 ../../README.md，示例工程见根目录 examples/）
└── versions/
    └── AM200MT460460FLS2/        # 本料号完整资料
        ├── README.md
        ├── README_EN.md
        ├── osptek.yml
        ├── images/
        ├── datasheets/       # 产品规格书 + 驱动/触摸 IC 数据手册
        ├── cad/              # 外形/盖板 CAD
        └── adapter/          # 转接板资料 + 转接板图片
```

## 购买链接

见[仓库首页](../../README.md#购买链接)。

## 技术支持

见[仓库首页](../../README.md#技术支持)。

---

<p align="center"><sub>© 2026 OSPTEK 鱼鹰光电 · 本仓库资料采用 CC BY 4.0 许可</sub></p>
