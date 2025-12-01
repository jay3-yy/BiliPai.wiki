# 开源许可与致谢

## 📜 项目协议

BiliPai 遵循 **GNU General Public License v3.0 (GPL-3.0)** 开源协议。

这意味着你可以自由地：
* **使用**: 在任何用途下运行本程序。
* **研究**: 研究本程序如何工作，并根据需要修改它。
* **分享**: 重新发布本程序的副本。
* **改进**: 改进本程序，并向公众发布你的改进版本。

但如果你分发了修改后的版本，必须遵守以下核心义务：
1.  **保持开源**: 你的修改版本必须也使用 GPL-3.0 协议进行开源。
2.  **不仅是二进制**: 你必须提供完整的源代码，而不仅仅是安装包 (APK)。
3.  **版权声明**: 必须保留原始版权声明和免责声明。

> 📄 查看完整的法律文本：[LICENSE](https://github.com/jay3-yy/BiliPai/blob/main/LICENSE)

---

## 🙌 API 参考与特别致谢

本项目的网络层实现离不开开源社区对 Bilibili 接口的探索与整理。没有前辈们的逆向分析与文档维护，BiliPai 将无法诞生。

**特别感谢以下项目提供的宝贵 API 资料：**

* **[Nemo2011/bilibili-api](https://github.com/Nemo2011/bilibili-api)**
    * 感谢该仓库提供的详尽 Bilibili API 收集与整理。它是本项目开发的重要参考资料，极大地降低了接口对接的难度。

---

## 🤝 第三方开源库致谢

BiliPai 的诞生离不开开源社区的贡献。我们在开发过程中使用了以下优秀的开源库：

### Android Jetpack & Google
* **Compose**: Android 的现代原生 UI 工具包。
* **Material Design 3**: Google 的最新设计系统。
* **Hilt**: 依赖注入框架。
* **Room**: 数据库持久层库。

### 网络与数据
* **Retrofit** (by Square): 类型安全的 HTTP 客户端。
* **OkHttp** (by Square): 高效的 HTTP & HTTP/2 客户端。
* **Kotlin Serialization**: Kotlin 官方序列化库。

### 图片与多媒体
* **Coil** (by coil-kt): 基于 Kotlin Coroutines 的图片加载库。
* **ExoPlayer / Media3**: Android 媒体播放器组件。
---

## ⚠️ 商用警告

**严禁将本项目用于任何商业盈利行为。**
虽然开源协议允许分发，但本项目涉及 Bilibili 的接口与数据，由于相关法律风险及免责声明的限制，我们强烈反对并禁止任何形式的付费销售、植入商业广告或进行其他营利性活动。