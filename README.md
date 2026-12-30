# 净画工坊 · 安卓发版与升级通道

工具型，客户自行下载安装

- 包名：待按 com.<主体>.<项目> 定（本仓库不含源码）
- 授权：本地授权码验签（D-1-3 判据 C）
- 五项永久不做见记忆树五·净画

## 一、这个仓库放什么

- 只放**发版产物**（APK）与更新说明，挂在 GitHub Release 上；
- **不放源码、不放入库令牌、不放任何客户名单与电话**；
- tag 即版本号（versionName），Release 说明即用户看到的更新说明。

## 二、固定链接（写死在 App 里，永久指向最新版）

资源名固定为 `JingHua.apk`：

    https://github.com/mz2032/jinghua/releases/latest/download/JingHua.apk

App 侧只查：

    https://api.github.com/repos/mz2032/jinghua/releases/latest

读 `tag_name` 比版本、取 `JingHua.apk` 的下载地址。

## 三、版本与回滚规则

- `versionCode` 只增不减，由 `发布.ps1` 自动递增，不手改清单；
- 每版必带回滚包：资源名 `JingHua_rollback.apk`，挂在**当前版本**的 Release 下，
  代码是上一版、`versionCode` = 当前 +100、`versionName` = 旧版号 + `r`；
- App 侧"退回上个版本"只回一步，安装成功后把旧 tag 写本地 `lastTag`。

## 四、发版流程

在项目目录跑（参数见《程序开发总纲》D-4-1）：

    pwsh -File 发布.ps1 -Token <令牌> -Repo mz2032/jinghua -Ver <版本号> -Feat "<本次新增>"

发版后两条验收缺一即记未完成：

1. 装包跑一遍主路径并截图；
2. 对上一版做一次回滚验证。

## 五、下载链路与兜底

GitHub 国内常不通，按序兜底镜像：`gh-proxy.com` → `ghproxy.net`，全失败才报错。
下载先写 `.part`、比对 `Content-Length`、校验文件头是 `PK`（防拿到 HTML 错误页），再改名 `update.apk`。


## 六、当前状态

- 仓库已建（公开），尚无 Release，首次发版后固定链接才会生效。
