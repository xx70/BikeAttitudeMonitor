# 使用GitHub Actions构建APK

## 步骤说明

### 1. 创建GitHub仓库

1. 在GitHub上创建一个新的公开仓库
2. 将 `BikeAttitudeMonitor` 文件夹中的所有内容推送到仓库

### 2. 启用GitHub Actions

GitHub Actions默认已启用，推送代码后会自动运行。

### 3. 触发构建

推送代码到 `main` 分支后，GitHub Actions会自动开始构建APK。

你也可以手动触发：
- 进入仓库的 `Actions` 标签页
- 选择 `Build APK` 工作流
- 点击 `Run workflow` 按钮

### 4. 下载APK

构建完成后：
1. 进入仓库的 `Actions` 标签页
2. 点击最新的工作流运行记录
3. 在页面底部找到 `Artifacts` 部分
4. 点击 `app-debug` 下载APK文件

### 5. 安装到手机

1. 将下载的APK文件传输到手机
2. 在手机上点击APK文件进行安装
3. 如果提示"未知来源"，需要在设置中允许安装

## 项目结构确认

确保你的仓库包含以下文件：
```
├── .github/
│   └── workflows/
│       └── build.yml          # GitHub Actions配置
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/bikeattitudemonitor/
│   │       ├── res/
│   │       └── AndroidManifest.xml
│   └── build.gradle
├── gradle/
│   └── wrapper/
│       └── gradle-wrapper.properties
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew                  # Linux/Mac脚本
├── gradlew.bat              # Windows脚本
└── .gitignore
```
