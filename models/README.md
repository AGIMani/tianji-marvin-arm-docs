# 左右臂三维模型

这两套模型对应 **MARVIN M6-S-L/R-CCS-696-V4.0**。每侧由一个底座、七节连杆和七个转动关节组成。URDF 定义父子连杆、关节原点、轴向、限位和惯性参数。STL 存放各刚体表面。左右臂应配各自的网格。

## 打开整臂

| 模型 | 带相对路径的查看版 | 厂家原始 URDF |
|---|---|---|
| 左臂 | [left/urdf/view.urdf](left/urdf/view.urdf) | [M6-S-L-CCS-696-V4.0](<left/urdf/Marvin M6-S-L-CCS-696-V4.0 urdf.urdf>) |
| 右臂 | [right/urdf/view.urdf](right/urdf/view.urdf) | [M6-S-R-CCS-696-V4.0](<right/urdf/Marvin M6-S-R-CCS-696-V4.0 urdf.urdf>) |

下载仓库后，用支持相对网格路径的 URDF 查看器打开对应的 `view.urdf`，保留同侧的 `urdf/` 与 `meshes/` 目录位置。查看版把原文件中 16 处 `package://…/meshes/` 引用改成 `../meshes/`。同一份 STL 同时供外观（visual）和碰撞（collision）几何引用。

URDF 的关节角以**弧度**表示，长度以**米**表示。每个关节的 `axis` 按其局部坐标系解释，`origin` 给出相邻连杆间的变换。要对照实物的转动方向和腕部耦合，请查厂家图 4-1、图 4-4。[关节与工作范围](../hardware/README.md)

## 单独查看零件

在 GitHub 中点开 STL 可以查看单件形状。下表按从底座到末端的运动链顺序排列。

| 刚体 | 左臂网格 | 右臂网格 |
|---|---|---|
| 固定底座 | [Base_L.STL](left/meshes/Base_L.STL) | [Base_R.STL](right/meshes/Base_R.STL) |
| 第 1 节连杆 | [Link1_L.STL](left/meshes/Link1_L.STL) | [Link1_R.STL](right/meshes/Link1_R.STL) |
| 第 2 节连杆 | [Link2_L.STL](left/meshes/Link2_L.STL) | [Link2_R.STL](right/meshes/Link2_R.STL) |
| 第 3 节连杆 | [Link3_L.STL](left/meshes/Link3_L.STL) | [Link3_R.STL](right/meshes/Link3_R.STL) |
| 第 4 节连杆 | [Link4_L.STL](left/meshes/Link4_L.STL) | [Link4_R.STL](right/meshes/Link4_R.STL) |
| 第 5 节连杆 | [Link5_L.STL](left/meshes/Link5_L.STL) | [Link5_R.STL](right/meshes/Link5_R.STL) |
| 第 6 节连杆 | [Link6_L.STL](left/meshes/Link6_L.STL) | [Link6_R.STL](right/meshes/Link6_R.STL) |
| 第 7 节连杆 | [Link7_L.STL](left/meshes/Link7_L.STL) | [Link7_R.STL](right/meshes/Link7_R.STL) |

## 原始模型包

两侧的原始 URDF 和 16 个网格取自随附的 FUSION 模型压缩包。可用以下 SHA-256 对照原包。查看版 URDF 是本资料库提供的路径适配。

| 厂家包名 | SHA-256 |
|---|---|
| `Marvin M6-S-L-CCS-696-V4.0 urdf (FUSION).rar` | `3420dab48daae27964dea5d9199044147777579a4b89de8a0db5d7c1fa6437cf` |
| `Marvin M6-S-R-CCS-696-V4.0 urdf (FUSION).rar` | `be5fd09c6e4a80f76ba07ccfc1f51746c567a9e56aa07430842105802f20d83a` |
