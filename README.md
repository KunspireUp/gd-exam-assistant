# 广东事业单位2027备考助手（Android 工程）

这是把原有 84 天备考助手封装成 Android 应用的 WebView 工程。安装后会以独立 App 图标启动，界面与原备考助手一致；计划和脚本均打包在 APK 内，不依赖网站或联网。

## 当前包含
- 84 天 / 12 周逐日学习安排
- 每日任务打卡与进度统计
- 每周复盘记录
- 面试训练题与答题提纲
- 错题记录
- 本地保存（WebView localStorage）
- 离线运行，无需网络权限

## 在 Android Studio 构建 APK
1. 电脑安装 Android Studio（建议较新版本）和 Android SDK Platform 35。
2. 解压本工程，在 Android Studio 选择 **Open**，打开 `GuangdongExamAssistant` 文件夹。
3. 使用 JDK 17；等待 Gradle 同步完成。
4. 选择菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)**。
5. Debug APK 输出位置：`app/build/outputs/apk/debug/app-debug.apk`。
6. 将 APK 传到安卓手机，允许该来源安装应用后安装即可。

本工程使用 Android Gradle Plugin 8.7.3、Gradle 8.9、compileSdk 35、minSdk 23。

## 不用本地配置环境：GitHub Actions 云端构建
1. 新建一个 GitHub 仓库，将本工程所有文件上传到仓库（包括隐藏的 `.github` 文件夹）。
2. 推送到 `main` 或 `master` 分支，或者在仓库 Actions 页面手动运行 **Build Android APK**。
3. 构建成功后，打开该次工作流页面底部的 **Artifacts**。
4. 下载 `guangdong-exam-assistant-debug-apk`，解压即可得到 `app-debug.apk`。

## 数据与隐私
- 学习记录保存在当前手机 App 的本地 WebView 存储中，不会自动上传服务器。
- 卸载 App、清除应用数据或更换手机可能导致记录丢失，请定期自行备份重要笔记。
- 当前为 Debug APK；如需公开分发或上架应用商店，需要另行配置签名密钥并构建 Release APK。

## 考试信息提示
2027 年广东省事业单位集中招聘的考试科目、题型、时间及岗位资格，以正式公告和岗位表为准。此 App 内的 12 周计划属于备考组织参考，可在公告发布后调整。
