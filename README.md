# 天机 MARVIN M6-CCS 机械臂资料库

广东天机智能系统的 **MARVIN M6-CCS** 是一款七轴机械臂。本库收录 **M6-S-L-CCS-696-V4.0 左臂** 和 **M6-S-R-CCS-696-V4.0 右臂** 的三维模型，以及厂家配套的机械、控制和运动学资料。第一次接触这款机械臂，可以从单臂的工作范围和腕部结构看起。

| 单臂自由度 | 手腕构型 | 最大工作半径 | 最大负载 | 重复定位精度 |
|---|---|---|---|---|
| 7 | CCS | 696 mm | 6 kg | ±0.03 mm |

数值取自厂家手册表 4-1 的 **Marvin M6-CCS** 列。选末端工具时，还要用手册第 4.7 节核对负载重心的位置。[使用说明书 · PDF 第 38 页](manufacturer/Marvin系列机器人使用说明书_1121200066_V2.2.pdf#page=38)

<img src="assets/m6-ccs-696-workspace.png" alt="厂家尺寸图，显示 M6-S-R-CCS-696-V4.0 右臂的扫掠范围和腕部转角" width="550">

*右臂动作范围。原图见厂家使用说明书，PDF 第 40 页，印刷页 31。* [查看原图](manufacturer/Marvin系列机器人使用说明书_1121200066_V2.2.pdf#page=40)

## 按用途查阅

| 想了解什么 | 仓库入口 |
|---|---|
| 七个关节怎么转、腕部有哪些组合限制、法兰在哪里 | [机械结构与规格](hardware/README.md) |
| 怎么找到安装图、接线图、报警代码和操作软件说明 | [厂家文件索引](manufacturer/文件索引.md) |
| 用 Python 或 C++ 读取机器人状态、查正逆运动学接口 | [控制与运动学 SDK 导读](sdk/README.md) |
| 看一侧整臂的结构，或单独查看底座和某节连杆 | [左右臂 URDF 与 STL 模型](models/README.md) |

## 厂家 GitHub

天机 MARVIN 系列有公开 SDK 仓库，上游 README 将项目列为该系列的开源仓库。AGIMani 的同名仓库是这个项目的 fork。本资料库的厂家文档固定到两者共有的提交 `53ebaa8`，三维模型的版本和来源单列在模型说明中。[厂家公开仓库](https://github.com/cynthia-you/TJ_FX_ROBOT_CONTRL_SDK) · [本库对应的上游版本](https://github.com/cynthia-you/TJ_FX_ROBOT_CONTRL_SDK/tree/53ebaa809c2ee5d90b9bed1cafd22c970bd24228) · [AGIMani 的 fork](https://github.com/AGIMani/TJ_FX_ROBOT_CONTRL_SDK)
