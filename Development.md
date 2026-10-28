# 开发与贡献

## 从源码构建

当前仓库 README 列出的环境为 **JDK 21** 和 **Android SDK 37**。Miuix 依赖通过 GitHub Packages 获取，需要在本机 Gradle 配置中提供 `gpr.user`、`gpr.key`，或设置 `GITHUB_ACTOR`、`GITHUB_TOKEN`。请勿把凭证提交到仓库。

```bash
git clone https://github.com/jay3-yy/BiliPai.git
cd BiliPai
./gradlew :app:assembleDev
```

开发包输出至 `app/build/outputs/bilipai/dev/`。`app/google-services.json` 为可选配置，缺失时跳过 Firebase。环境和构建方式如有变化，以 [项目 README](https://github.com/jay3-yy/BiliPai#构建) 和仓库配置为准。

## 参与项目

- [提交问题或建议](https://github.com/jay3-yy/BiliPai/issues/new/choose)；反馈前可先查看 [常见问题](FAQ)。
- [查看 Pull Request](https://github.com/jay3-yy/BiliPai/pulls) 并参与代码或文档改进。
- 阅读 [项目 README](https://github.com/jay3-yy/BiliPai) 和 [插件资料](https://github.com/jay3-yy/BiliPai/tree/main/plugins)。
