# 自行车姿态监测 App

Android应用，用于通过HC-05蓝牙模块接收自行车姿态数据并实时绘制横滚角曲线。

## 功能特性

- 蓝牙设备搜索和连接（支持HC-05经典蓝牙）
- 实时接收并解析姿态数据（格式：#Rol-0.6#DUTY9）
- 实时绘制横滚角曲线（纵轴±15度，横轴时间）
- 保存历史数据
- 数据导出为CSV文件

## 数据格式

蓝牙数据格式：`#Rol-xx.x#DUTYxx`

- `Rol`: 自行车横滚平衡角度（度）
- `DUTY`: 轨迹循迹的车头转向角

## 使用说明

1. 在Android Studio中打开项目
2. 连接Android设备或启动模拟器
3. 点击"运行"按钮安装应用
4. 确保手机蓝牙已开启
5. 点击"搜索设备"按钮
6. 选择HC-05蓝牙设备进行连接
7. 开始接收并显示姿态数据

## 技术栈

- 语言：Kotlin
- 最低SDK：API 24 (Android 7.0)
- 目标SDK：API 34
- 图表库：MPAndroidChart v3.1.0

## 权限说明

应用需要以下权限：

- 蓝牙权限：用于搜索和连接蓝牙设备
- 存储权限：用于导出CSV数据文件

## 项目结构

```
app/
├── src/main/
│   ├── java/com/example/bikeattitudemonitor/
│   │   ├── MainActivity.kt          # 主界面
│   │   ├── BluetoothManager.kt      # 蓝牙管理
│   │   └── DeviceAdapter.kt         # 设备列表适配器
│   ├── res/
│   │   ├── layout/                  # 布局文件
│   │   └── values/                  # 资源文件
│   └── AndroidManifest.xml          # 清单文件
└── build.gradle                     # 应用级构建配置
```
