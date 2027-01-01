# 七星红果

七星红果是一款短剧播放客户端，支持 Windows 电脑与 Android 手机。

- 首页：支持频道切换与场景-题材筛选三级分类，继续观看直达续播；今日推荐以多部横向滑动卡片展示，推荐墙统一卡片样式并自动加载。
- 播放：支持选集、弹幕（含表情）、画面模式切换与播放控制层，按集记录播放进度、再次打开自动续播；系列剧在详情页展示全季列表并可切换，自动连播可衔接下一季；播放错误按类型提示并支持可重试错误自动重试；安卓端支持长按调节亮度与音量，主界面锁定竖屏。
- 数据：双端内置目录数据缓存，网络不可用时自动回退到最近缓存内容。
- 其他：支持搜索（联想下拉、空态热搜与本地搜索历史）、排行榜、收藏与观看历史，Windows 端使用正式品牌图标；设置页分为「通用 / 更新 / 关于」，规则支持在线热更新，双端均可在软件内检查并安装更新。

本仓库仅用于发布安装包与更新清单，不存放源代码。

## 当前版本

**1.2.0.0**

- 更新日志：[CHANGELOG.md](CHANGELOG.md)（按版本倒序，记录每个版本用户可感知的变化）

## 下载

| 平台 | Gitee 下载（首选） | GitHub 下载（备用） |
|---|---|---|
| Windows 电脑版 | [七星红果-电脑版-1.2.0.0.zip](https://gitee.com/fjcq/qixinghongguo/releases/download/v1.2.0.0/qxhg-windows-1.2.0.0.zip) | [七星红果-电脑版-1.2.0.0.zip](https://github.com/fjcq/qixinghongguo/releases/download/v1.2.0.0/qxhg-windows-1.2.0.0.zip) |
| Android 手机版 | [七星红果-安卓版-1.2.0.0.apk](https://gitee.com/fjcq/qixinghongguo/releases/download/v1.2.0.0/qxhg-android-1.2.0.0.apk) | [七星红果-安卓版-1.2.0.0.apk](https://github.com/fjcq/qixinghongguo/releases/download/v1.2.0.0/qxhg-android-1.2.0.0.apk) |

- 历史版本：[Gitee Releases](https://gitee.com/fjcq/qixinghongguo/releases) ｜ [GitHub Releases](https://github.com/fjcq/qixinghongguo/releases)

## 安装

- Windows：解压 `七星红果-电脑版-1.2.0.0.zip`，双击其中的 `QixingHongguo.Wpf.exe` 运行。
- Android：打开 `七星红果-安卓版-1.2.0.0.apk` 安装；如系统提示，请允许「安装未知来源应用」。

## 更新方式

1. 软件内更新（推荐）：打开客户端，进入「设置 → 更新 → 检查更新」，按提示下载并安装新版本；Windows 端会自动替换文件并重启。
2. 手动更新：回到本页下载最新版本安装包，直接覆盖安装即可，无需先卸载旧版本。

## 注意事项

- Windows 电脑版需要预装 .NET 10 Desktop Runtime（x64），缺少时系统会提示下载安装。
- Android 手机版要求 Android 8.0 及以上（API 26+）。
- 下载线路：Gitee 为首选，GitHub 为备用；一条线路较慢时可换另一条重试。
- 请只从本仓库的 Releases 页面下载安装包，不要使用来源不明的第三方安装包。
- 安装包与更新清单均带数字签名与哈希校验，请勿修改下载文件。
