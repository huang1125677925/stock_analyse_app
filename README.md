# 股票分析系统 · 安卓 App

基于 `stock_analyse/vue-frontend` 网页前端构建的安卓客户端。采用 **WebView 混合** 架构：
一个原生 Kotlin 外壳全屏加载线上前端站点，因此所有页面、布局、ECharts 图表、
登录/注册、Bearer Token 与 CSRF 认证都与网页端完全一致，后端也直接复用网页前端使用的
Django 服务。

## 架构

- 单 `Activity` + 全屏 `WebView`（`app/src/main/java/cn/huanguncle/stockapp/MainActivity.kt`）
- 加载地址由 `BuildConfig.BASE_URL` 决定：
  - `prod` 渠道 → `https://www.huanguncle.cn/`（默认，生产后端）
  - `dev` 渠道 → `http://10.0.2.2:8000/`（安卓模拟器访问本机 `127.0.0.1:8000` 的 Django）
- 已启用：JavaScript、DOM Storage（`localStorage` 存放登录 token）、Cookie（CSRF）、
  下拉刷新、加载进度条、断网重试页、系统返回键回退网页历史、外部链接跳系统浏览器、
  文件选择、启动闪屏。

## 页面覆盖

线上前端的全部页面均通过站内路由与菜单直接可用，无需在原生侧重写：
大盘概览（指数 RPS / 估值 / 资金分析）、行业跟踪（申万估值、RPS 排名、宽度 / 成交额 /
资金流、ETF 分析）、股票实战（打板 / 波段），以及登录 / 注册 / 重置密码。

## 构建

需要 JDK 17 与 Android SDK（platform 35、build-tools 36）。`local.properties` 已指向
`~/Library/Android/sdk`。

```bash
# 生产渠道 Debug 包
./gradlew assembleProdDebug

# 安装到已连接的设备 / 模拟器
./gradlew installProdDebug

# 本机开发后端（先在本机 127.0.0.1:8000 启动 Django）
./gradlew installDevDebug

# 生产 Release 包（未配置签名，产出 unsigned APK）
./gradlew assembleProdRelease
```

产物路径：`app/build/outputs/apk/<flavor>/<buildType>/`

也可直接用 Android Studio 打开本目录，Gradle 同步后运行 `app` 配置。

## 技术栈

- AGP 8.7.3 / Gradle 8.9 / Kotlin 2.0.21
- `compileSdk` / `targetSdk` 35，`minSdk` 24
- androidx：appcompat、swiperefreshlayout、core-splashscreen、webkit、material

## 说明

- 默认使用生产 HTTPS 后端；`network_security_config.xml` 仅对本地 `10.0.2.2` / `localhost`
  放行明文，生产域名强制 HTTPS。
- 应用不申请相机 / 麦克风等硬件权限，网页发起的相关请求会被拒绝。
- 如需离线内置前端资源包，可后续将 `vue-frontend/dist` 打入 `assets/` 并改为本地加载，
  但需处理跨域 Cookie / CSRF，当前方案同源加载最稳妥。
