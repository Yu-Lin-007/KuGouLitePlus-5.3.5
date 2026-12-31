# 更新日志（适配版）

原版作者 bldf1，目标酷狗概念版 v5.2.9。本适配版在此基础上适配 v5.3.5。

## 1.3.23
1.2.9 基底新增导出日志，并修复面板越界：

- 设置面板底部新增「导出日志」，打包到 Download `kugou_log_时间.txt`（日志可能含 token，公开分享前请检查）。
- 修复面板构建 ArrayIndexOutOfBoundsException：点击监听 packed-switch 表只有 4 项却有越界索引；导出日志改用新 case 4、表扩到 5 项，case 3 恢复点遮罩关闭面板。长按呼出、点遮罩关闭、导出日志互不冲突。
- 保留 1.2.5–1.2.9 全部 5.3.5 修复与上游功能，关于页含本仓库链接与上游致谢。
- 签名与 1.2.6 起版本相同，可直接覆盖安装，LSPosed 作用域不变。versionCode 31。
- APK SHA256：`4874f6dbe42a0c40795cbf20ae4b657dfe07e2a4cbde3380e4eb2ae76a83457c`

## 1.2.9
修复「我的」页「福利与活动」文字复活、VIP 角标恢复显示：

- 福利文字：会员栏文本规则藏后被宿主复活（文本卡片隐藏不带复活压制标记），签到条 id 规则 `ist`/`bsb` 在 5.3.5 已漂移。换用 5.3.5 我的页正确资源名 `ipu`（「福利与活动」标题）+ `ipv`（「天天签到兑免费VIP」副标题），id 规则隐藏带复活压制标记。
- VIP 角标：1.2.7 中和 `c6u`/`apj` 后无规则覆盖。换用 `c6y`（头像旁 VIP 角标图）+ `c6z`（其父容器），铃铛 `c6u` 未动。
- 签名与 1.2.6/1.2.7/1.2.8 相同，可直接覆盖安装。
- APK SHA256：`9d7dabb60737896c5d399abc5654371d14b60b304c9462cd6d329f3c754d42e4`

## 1.2.8
全面审计 36 条 UI 净化规则、17 个广告视图出生拦截类、Activity/URL 拦截名单、自动点击名单、网络拦截名单及全部类名字符串：

- Activity 拦截名单通用子串误杀修复：`Sign` 误杀个性签名编辑/会签页，`Vip` 误杀 EQ 音效 Viper 三页，`Receive` 误杀消息图片预览。已中和/收窄为 `VipInfo`，自动点击名单同步。
- 资源 id `gu3`/`gu4`/`dq4` 在 5.3.5 已漂移到扫描设置/本地扫描/弹窗布局，已中和（副作用：搜索推广关闭钮、自律入口可能回来）。
- 出生拦截 `FeeV4PlayVideoView` 在 5.3.5 是接口、必然失效，换成 `SPlayerAdsView`。
- 确认正常：38 个类名全在；日志触发的 id 规则均在预期页面生效；日志无失败/异常行。
- 未解决：广告视图出生拦截 8/17，未装的 9 个推断为 NativeAdContainer 子类 + FeeV4 接口，发现页广告靠扫描兜底，需真机看残留。

详见 [审计报告-1.2.8.md](审计报告-1.2.8.md)。

## 1.2.7
修复「我的」页右上角铃铛不见、只剩红点：

- 根因：模块「我的页会员角标」规则按资源名 `c6u` 隐藏 View，5.3.5 资源名重排后 `c6u` 变成了顶栏消息铃铛，被误杀。
- 会员角标规则 `c6u`/`apj` 中和；顶栏红点规则 `ip9`/`f5k`/`c6_` 中和；TAB 角标 `at4`/`at5`/`at6`/`at7` 中和；右下角加号去掉通用类名 `KGTransImageView`。
- 副作用：红点/会员角标不再隐藏、加号可能回来。

## 1.2.6
修复「我的」页右上角消息铃铛点不开（初步）：

- Activity 启动拦截名单通用子串 `WebActivity`/`H5Activity`/`BrowserActivity` 收窄为具体类名，保留推广拦截与 URL 关键词过滤。
- 签名更换（1.2.5 keystore 密码未记录），安装前需卸载 1.2.5。

## 1.2.5
适配酷狗概念版 5.3.5 首版：

- `com.kugou.android.ads.tme.views.TmePlayerVideoAdsView` → `com.kugou.android.app.ads.tme.views.TmePlayerVideoAdsView`
- `com.kugou.android.rnf.DiscoveryVerticalKGRecyclerView` → `com.kugou.android.app.home.discovery.widget.DiscoveryVerticalKGRecyclerView`
- 模块 dex 中 38 个酷狗/GDT/腾讯类名字符串逐个核对，除上述 2 个改名外均存在。
- 签名与原版不同，安装前需卸载旧版 1.2.4 并重新勾选作用域。

## 1.2.4（原版，bldf1）
目标酷狗概念版 v5.2.9。修复播放页「更多」菜单打不开、切歌顶栏残留半透明标题、播放页书签占位隐藏、冷启动崩溃、发现页听歌识曲误伤。
