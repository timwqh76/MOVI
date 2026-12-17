# 影视导航（安卓 APP）

功能：搜索影视，查询片子在【泰国】哪些官方平台可看（Netflix、iQIYI、WeTV、Viu 等），点击跳转官方 App 或网页。数据来自 TMDB，平台数据由 JustWatch 提供。

## 一、申请 TMDB API Key（2 分钟，免费）
1. 注册 https://www.themoviedb.org
2. 头像 → 设置 → API → 申请（个人/非商业用途即可）
3. 复制 "API Key" 或 "API 读取访问令牌"，两种都支持

## 二、云端编译 APK（不需要安装 Android Studio）
1. 注册 GitHub，新建一个私有仓库（例如 movie-nav）
2. 把本文件夹的全部内容上传到仓库（网页上点 Add file → Upload files；注意 .github 文件夹也要上传）
3. 进入仓库的 Actions 页面 → Build APK → Run workflow
4. 约 3~5 分钟后，在该次运行页面底部 Artifacts 下载 movie-nav-apk，解压得到 app-debug.apk
5. 发到手机安装（需允许“安装未知来源应用”），打开后到“设置”填入 TMDB API Key

## 三、不想编译？直接当网页 APP 用
把 www 文件夹部署到任意 HTTPS 静态托管（如 GitHub Pages），用手机 Chrome 打开，菜单 → 添加到主屏幕。

## 说明
- 点击平台时，Netflix / iQIYI / Prime Video / YouTube / Apple TV 会直接搜索片名；其他平台会打开 TMDB 的“在哪看”页面，由它再跳转到官方平台。
- 泰国地区未上架的片子会显示“暂无上架数据”，这是真实情况，不是故障。
- APK 为 debug 签名，自用安装没有问题；如需上架应用商店再做正式签名。
- 默认应用图标为 Capacitor 自带图标，后续可替换。
