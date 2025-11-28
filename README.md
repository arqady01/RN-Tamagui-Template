# 欢迎使用你的 Expo 应用 👋

这是一个通过 [`create-expo-app`](https://www.npmjs.com/package/create-expo-app) 创建的 [Expo](https://expo.dev) 项目。

## 技术栈概览

- **运行时与平台**：Expo SDK 54（启用新架构与 React Compiler 实验）结合 Expo Router 6，可面向 iOS、Android 与 Web 同时开发。
- **前端框架**：React 19 与 React Native 0.81.5，并通过 react-native-web 在浏览器端复用组件。
- **UI 方案**：Tamagui（`@tamagui/core`、`@tamagui/config`）提供跨端样式与组件，配合 Expo 的字体、图标、图像等内置模块。
- **导航与动画**：React Navigation 7 系列（bottom-tabs、elements、native）以及 react-native-reanimated、react-native-gesture-handler 等手势与动画库。
- **绘图与可视化**：`@shopify/react-native-skia` 2.2.12 已添加到依赖，可用于高性能 Canvas 渲染，目前尚未在示例代码中调用，可在需要自定义绘图时接入。
- **工具链**：TypeScript 5.9、ESLint 9（`eslint-config-expo`）以及 Expo CLI 指令（start/android/ios/web/reset-project）。

## 快速开始

1. 安装依赖

   ```bash
   npm install
   ```

2. 启动应用

   ```bash
   npx expo start
   ```

命令执行后，你可以根据提示选择：

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)（开发构建）
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)（Android 模拟器）
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)（iOS 模拟器）
- [Expo Go](https://expo.dev/go)，用于快速体验的轻量沙盒

开始开发时，只需编辑 **app** 目录下的文件；本项目使用 [基于文件的路由](https://docs.expo.dev/router/introduction)。

## 获取全新空白项目

准备好重置时，运行：

```bash
npm run reset-project
```

该命令会将示例代码移动到 **app-example** 目录，并新建一个空的 **app** 目录，方便你从零开始。

## 了解更多

想深入学习如何使用 Expo 开发项目，可参考：

- [Expo 文档](https://docs.expo.dev/)：涵盖基础概念与[进阶指南](https://docs.expo.dev/guides)。
- [Learn Expo 教程](https://docs.expo.dev/tutorial/introduction/)：手把手带你完成一个可同时运行在 Android、iOS 与 Web 的应用。

## 加入社区

加入全球开发者社区，一起构建跨平台应用：

- [Expo GitHub](https://github.com/expo/expo)：浏览与贡献开源代码。
- [Discord 社区](https://chat.expo.dev)：与其他 Expo 用户交流、提问。
