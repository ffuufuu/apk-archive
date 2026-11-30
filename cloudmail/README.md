# Cloud Mail · 安卓客户端归档

包名 `xyz.p550556.mail`，站点 https://mail.550556.xyz ，源码在 [ffuufuu/cloud-mail](https://github.com/ffuufuu/cloud-mail) 之外的本地工程（WebView 壳，aapt2 + javac + d8 + apksigner 构建）。

## 版本

| 版本 | versionCode | 文件 | 说明 |
|---|---|---|---|
| 1.0.0 | 1 | `history/CloudMail-1.0.0.apk` | 首个版本：WebView 壳 + 下载/上传/错误页/返回键 |
| 1.1.0 | 2 | `CloudMail-1.1.0.apk` | 单一首屏封面，去掉「加载两次」观感；Android 12 Splash 配色；热启动；入口改根路径 |

## 签名

keystore `cloudmail.jks`，alias/key/storepass 均为 `cloudmail`，v1+v2+v3。升级必须用同一份证书才能覆盖安装。
