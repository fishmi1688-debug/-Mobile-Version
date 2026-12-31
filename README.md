# 髋行智控 · Android 手机端

面向髋关节助力外骨骼的 Android 应用，集 **多传感器数据采集、步态设备控制、助力参数调节与 Rokid 智能眼镜联动** 于一体。

手机端通过 BLE 连接步态主控、Xsens DOT 和压力鞋垫，通过 Rokid CXR SDK 与眼镜通信，并可调用视觉模型分析眼镜拍摄的路况图像。

## 系统组成

```mermaid
flowchart LR
    Sensors[Xsens DOT / 压力鞋垫] -->|BLE| Phone[髋行智控手机端]
    Phone <-->|BLE| Control[gait_control_ws 步态主控]
    Phone <-->|Rokid CXR| Glasses[rokid 眼镜端]
    Phone -->|图像分析请求| API[视觉模型 API]
    API -->|路况结果| Phone
    Phone --> CSV[采集数据与步态 CSV]
```

| 项目 | 职责 |
| --- | --- |
| **mobile（本项目）** | 操作界面、设备管理、数据采集、参数配置与眼镜联动 |
| gait_control_ws | ROS 2 步态分析、IMU 接入和 RS02 双侧电机控制 |
| rokid | 眼镜端预测启停交互与识别结果展示 |

## 主要功能

### 多传感器数据采集

- 扫描和连接 Xsens DOT IMU、V1 / V2 压力鞋垫。
- 设置传感器佩戴部位、输出频率、滤波配置及采集字段。
- 管理测试者信息、步态类型和采集会话。
- 提供数据采集 V2 入口，支持创建、编辑和切换实验标签。
- 查看实时采集曲线，并在停止采集后导出 CSV。

### 外骨骼控制与步态监测

- 通过 BLE 连接步态主控，查询设备状态与接收实时数据。
- 切换平地行走、上下坡、骑行、上下楼梯及测试模式。
- 调整屈曲 / 伸展助力曲线、峰值力矩、相位偏置和摆动阈值。
- 提供助力启停、紧急停止、电机使能及机械零点设置操作。
- 展示步态实时曲线，自动记录收到的步态遥测数据。

### Rokid 眼镜联动

- 按 Rokid AI 授权流程连接眼镜，查看设备信息并调整亮度、音量等设置。
- 接收眼镜端的预测启停指令，发起眼镜拍照与路况分析流程。
- 调用兼容 OpenAI Chat Completions 接口的视觉模型，将识别结果回传眼镜。
- 在应用内配置 API 的 Base URL、API Key 和模型名称。

## 开发与运行环境

| 项目 | 当前配置 |
| --- | --- |
| 开发语言 | Kotlin / Java，Android XML 界面 |
| Android 最低版本 | Android 12，API 31 |
| Compile / Target SDK | API 36 |
| Android Gradle Plugin | 8.13.2 |
| Gradle Wrapper | 8.13 |
| Kotlin Gradle 插件 | 2.0.21 |
| Gradle 运行 JDK | 建议 JDK 17；源码的 JVM 目标为 11 |
| 核心依赖 | Material Components、MPAndroidChart、Gson、OkHttp、Xsens DOT SDK、Rokid CXR-L SDK |
| 调试设备 | 支持 BLE 的 Android 真机；眼镜功能另需配套 Rokid 设备 |

## 快速开始

### 1. 导入项目

使用支持当前 AGP 版本的 Android Studio 打开本仓库，安装 Android SDK 36，将 Gradle JDK 配置为 JDK 17，并完成 Gradle 同步。

Xsens 本地 SDK 位于 `app/libs/`，当前构建引用 `XsensDotSdkCore2.aar`。Rokid 依赖由项目中配置的 Maven 仓库下载，首次构建需要能访问 Google Maven、Maven Central、JitPack 和 Rokid Maven。

### 2. 构建和安装

在仓库根目录执行：

```powershell
# Windows PowerShell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:installDebug
```

```bash
# Linux / macOS
chmod +x gradlew
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

安装前需连接已开启 USB 调试的手机。应用包名为 `com.example.mobile`，桌面名称为“髋行智控”。

**构建输出位置：** 当前 [app/build.gradle.kts](app/build.gradle.kts) 将模块输出配置为 `/tmp/pc-test-mobile-app-build`，该设置针对 Linux 环境，APK 位于该目录下的 `outputs/apk/debug/`。跨平台使用时，建议移除构建文件中的 `layout.buildDirectory.set(...)`，恢复常规的 `app/build/` 输出位置，再执行构建或安装命令。

### 3. 选择使用场景

| 首页入口 | 使用方式 |
| --- | --- |
| 数据采集 | 扫描并连接 IMU / 鞋垫，配置传感器与测试信息，开始采集，结束后查看导出文件 |
| 数据采集 V2 | 在采集流程中增加标签管理，记录不同动作或实验阶段 |
| 外骨骼系统 | 连接步态主控，查看曲线、调整助力参数，并按需连接 Rokid 眼镜 |

首次使用时，根据系统提示授予蓝牙扫描、连接及必要的定位权限。传感器采集可独立使用；外骨骼控制需要配套主控在线，眼镜功能需要完成 Rokid SDK 授权与连接。

## 连接步态主控

1. 在 Linux 主控上部署并启动 `gait_control_ws`。
2. 在手机的外骨骼系统入口中扫描并连接 `GaitControl`。
3. 等待 BLE 服务发现、通知订阅和状态握手完成。
4. 查看设备状态，选择运动模式后进行助力操作或参数调节。

两端使用相同的 BLE UUID：

| 用途 | UUID |
| --- | --- |
| 服务 | `f9c2d0b4-9c48-4d4a-925b-0c42f3a9b002` |
| 数据通知 | `f9c2d0b4-9c48-4d4a-925b-0c42f3a9b003` |
| 控制写入 | `f9c2d0b4-9c48-4d4a-925b-0c42f3a9b004` |

协议定义见 [GaitProtocol.kt](app/src/main/java/com/example/mobile/GaitProtocol.kt)，模式默认值见 [GaitMotionModes.kt](app/src/main/java/com/example/mobile/GaitMotionModes.kt)。与主控配合更新时，应同步核对模式编号和参数字段。

## 眼镜与视觉模型配置

1. 在 Rokid 眼镜上安装配套 `rokid` 应用。
2. 在手机端完成 Rokid AI 授权和眼镜连接。
3. 打开“路况分析 API 参数”，填写自己的 Base URL、API Key 和模型名称后保存。
4. 在眼镜端点击“开始预测”，手机端会发起拍照、图像分析和结果回传；点击“停止预测”结束流程。

当前默认 Base URL 为 `https://dashscope.aliyuncs.com/compatible-mode/v1`，默认模型名称为 `qwen3-vl-flash`。也可填写其他兼容接口及支持图像输入的模型；可用模型和访问凭据以实际服务为准。

图像采集按约 1 秒的调度间隔发起，代码会避免重复提交尚未完成的采集与分析任务，实际结果更新速度取决于眼镜连接、网络和模型响应时间。

## 数据保存

| 数据 | 保存位置 | 说明 |
| --- | --- | --- |
| 传感器采集 CSV | `Download/collection/<会话目录>/` | 停止采集后从应用专属目录导出 |
| 步态遥测 CSV | `Download/gait_data/<会话目录>/gait_telemetry.csv` | 收到步态曲线数据后自动记录 |
| 步态会话鞋垫数据 | 同次 `Download/gait_data/` 会话目录 | 接入鞋垫时按设备分别保存 |

步态遥测字段：

```text
local_time,plot_ts,left_angle,right_angle,angle_diff,phase,assist,assist_enabled
```

## 目录结构

```text
mobile/
├── app/
│   ├── libs/                               # Xsens 本地 SDK
│   └── src/main/
│       ├── java/com/example/mobile/
│       │   ├── EntryActivity.kt             # 首页功能入口
│       │   ├── DataCollectionActivity.kt    # 多传感器采集与标签
│       │   ├── XsensDotManager.kt           # Xsens DOT 管理
│       │   ├── InsoleV1Parser.kt            # V1 鞋垫协议解析
│       │   ├── InsoleV2Parser.kt            # V2 鞋垫协议解析
│       │   ├── GaitBluetoothConnector.kt    # 步态主控 BLE 连接
│       │   ├── GaitParameterActivity.kt     # 助力参数与曲线编辑
│       │   ├── GaitRealtimePlotActivity.kt  # 步态实时曲线
│       │   ├── MainActivity.kt              # 外骨骼系统与眼镜联动
│       │   ├── RokidBluetoothConnector.kt   # Rokid 会话与消息
│       │   └── RoadConditionAnalyzer.kt     # 视觉模型请求与结果处理
│       └── res/                            # 布局、图标和文字资源
├── gradle/                                 # 依赖版本与 Gradle Wrapper
└── app/build.gradle.kts                     # Android 构建配置
```
