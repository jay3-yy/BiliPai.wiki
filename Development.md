# 构建指南

如果你想参与 BiliPai 的开发，或者想体验最新的开发版功能，可以按照以下步骤自行构建。

## 环境准备

请确保你的开发环境满足以下要求：

* **IDE**: Android Studio Koala / Ladybug 或更新版本。
* **JDK**: JDK 17 或 JDK 21。
* **Android SDK**: 确保安装了最新的 Android SDK Platform。

## 编译步骤

1.  **克隆仓库**:
    ```bash
    git clone [https://github.com/jay3-yy/BiliPai.git](https://github.com/jay3-yy/BiliPai.git)
    cd BiliPai
    ```

2.  **配置 (可选)**:
    * 项目通常可以直接编译运行。如果涉及特定的 API Key 配置，请参考根目录下的 `local.properties.example` (如果有)。

3.  **构建**:
    * **Windows**:
      ```powershell
      .\gradlew assembleDebug
      ```
    * **macOS / Linux**:
      ```bash
      ./gradlew assembleDebug
      ```

4.  **运行**:
    连接 Android 设备，在 Android Studio 中点击 ▶️ **Run** 按钮即可。

## 技术栈

* **语言**: Kotlin
* **UI**: Jetpack Compose (Material 3)
* **网络**: Retrofit + OkHttp
* **图片加载**: Coil
* **架构**: MVVM / MVI