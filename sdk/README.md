# 控制与运动学 SDK 导读

**控制 SDK** 负责与控制器通信，读取关节反馈、设置控制模式和发送命令。**运动学 SDK** 根据机型参数计算几何关系，例如由七个关节角计算末端位姿，或给定末端目标与参考关节角求一组逆解。只想理解手臂几何时，可从运动学文档和模型开始。[厂家 SDK 总说明](../manufacturer/README.md) · [模型导览](../models/README.md)

## 接口文档

| 要做的事 | Python | C++ |
|---|---|---|
| 查控制器连接、状态反馈、关节命令、控制模式和采样接口 | [控制接口](../manufacturer/python_doc_contrl.md) | [控制接口](../manufacturer/c++_doc_contrl.md) |
| 查正解、逆解、零空间参数和雅可比 | [运动学接口](../manufacturer/python_doc_kine.md) | [运动学接口](../manufacturer/c++_doc_kine.md) |
| 找调用示例、了解示例文件的分工 | [Python 示例导读](../manufacturer/DEMO_PYTHON/readme.md) | [C++ 示例导读](../manufacturer/DEMO_C++/readme.md) |

### 读一个正逆解示例

1. 先核对机型。厂家随 V4.0 的 M6-CCS 提供 `ccs_m6_40.MvKDCfg`，MarvinPlatform 的说明也列出了 V3.1 的另一套参数。[V4.0 原始参数文件](../manufacturer/CommonConfig/ccs_m6_40.MvKDCfg) · [厂家机型说明](../manufacturer/MarvinPlatform_EN/README.md)
2. 做正解时，输入一侧手臂的七个关节角，计算工具中心点（TCP）在基坐标系下的 4×4 位姿矩阵。厂家 Python 接口以度表示输入关节角，以毫米表示位置向量。URDF 中的关节角以弧度表示。[Python 运动学文档](../manufacturer/python_doc_kine.md) · [模型单位](../models/README.md)
3. 做逆解时，除目标位姿外，还要关注参考关节角和零空间参数。七轴结构对同一个末端目标可能有多组关节解，参考构型会影响求解结果。[逆解结构体与零空间参数](../manufacturer/python_doc_kine.md)

## 库、示例和操作界面

| 厂家组件 | 用途 |
|---|---|
| `contrlSDK`、`contrlSDK100343` | 两套控制通信实现。选库前核对控制器系统版本，厂家说明列出了 100343 协议的兼容条件。[原控制库说明](../manufacturer/contrlSDK/readme.md) · [100343 说明](../manufacturer/contrlSDK100343/readme.md) |
| `kinematicsSDK`、`SDK_PYTHON` | 运动学库的编译说明，以及 Python 接口如何使用控制库与计算库。[运动学库说明](../manufacturer/kinematicsSDK/readme.md) · [Python 封装说明](../manufacturer/SDK_PYTHON/readme.md) |
| `MarvinPlatform` | 厂家上位机。操作课件的第 3–21 张讲基础操作，第 22–23 张讲位置模式，第 24–30 张讲阻抗控制，第 31 张起讲轨迹等功能。[软件说明](../manufacturer/MarvinPlatform_EN/README.md) · [48 张操作课件](../manufacturer/MarvinPlatform_EN/天机Marvin系列MarvinPlatform软件使用说明2601.pptx) |

完整源码、各平台动态库和示例程序可在同一上游提交中查看。[厂家 SDK 源码](https://github.com/cynthia-you/TJ_FX_ROBOT_CONTRL_SDK/tree/53ebaa809c2ee5d90b9bed1cafd22c970bd24228) · [Python 示例目录](https://github.com/cynthia-you/TJ_FX_ROBOT_CONTRL_SDK/tree/53ebaa809c2ee5d90b9bed1cafd22c970bd24228/DEMO_PYTHON) · [C++ 示例目录](https://github.com/cynthia-you/TJ_FX_ROBOT_CONTRL_SDK/tree/53ebaa809c2ee5d90b9bed1cafd22c970bd24228/DEMO_C%2B%2B)
