# Safari 保护开启指南：真实录屏图解

**中文** | [English](README.en.md)

本分支根据 2026 年 12 月 3 日提供的实际操作录屏，整理了 **8 个关键步骤、11 张真实截图**。

## 如何查看

- 英文网页版：[en.html](en.html)，英文图文说明：[README.en.md](README.en.md)。中英文网页顶部均可切换语言。

- 下载或克隆本分支后，用浏览器打开 [index.html](index.html)：包含点击位置红框、截图放大和打印样式，所有图片均已内嵌，可离线使用。
- 也可以直接阅读下面的 GitHub 图文步骤，点击截图查看原图。
- [screenshots/](screenshots/) 保存全部截帧；[steps.json](steps.json) 保存步骤说明、视频时间点和红框百分比坐标，便于后续接入 App。
- [previous-guide.html](previous-guide.html) 保留创建分支时的原教程，使用现有 `guide_assets/` 素材。

本次仅上传到独立分支，没有合并 `main`，也没有修改 GitHub Pages 发布配置。在线站点是否使用此分支，取决于仓库的 Pages 配置；本次不切换线上教程。

## 完整操作流程

开启 Safari 扩展 → 允许网站访问 → 下载并保存规则 → 开启 App 保护 → 返回 Safari 刷新。

截图为英文系统界面，下面同时说明中文含义。截图中的开关状态、规则数量均来自录屏，未进行修改。HTML 页面额外叠加红框；本 README 展示的是原始截帧。

### 1. 在 Safari 打开一个网页

使用 Safari 打开任意普通网页。找到地址栏旁的页面菜单，录屏中位于底部地址栏左侧。无需访问录屏里演示的网站。

> 菜单位置会随 iOS 版本、地址栏布局变化；请寻找地址栏旁的页面菜单图标。

**录屏 00:21 · 点击地址栏左侧的页面菜单**

<a href="screenshots/01-page-menu.jpg"><img src="screenshots/01-page-menu.jpg" width="260" alt="点击地址栏左侧的页面菜单"></a>

### 2. 进入“管理扩展”

在页面菜单中，点击 Manage Extensions（管理扩展）。部分系统会先显示“扩展”，再进入“管理扩展”。

**录屏 00:23 · 点击 Manage Extensions（管理扩展）**

<a href="screenshots/02-manage-extensions.jpg"><img src="screenshots/02-manage-extensions.jpg" width="260" alt="点击 Manage Extensions（管理扩展）"></a>

### 3. 开启本应用的两个扩展

打开 Ad Blocker（内容拦截器）和 Ad Blocker Safari Companion（增强扩展），再点击右上角蓝色对勾完成。辨认本 App 的红色 AD 图标。

> 这张截图中第二个开关仍是灰色，表示尚未开启，需把它打开。扩展名称可能随 App 版本变化；其他应用的开关不需要操作。

**录屏 00:27 · 打开这两项开关，再点右上角蓝色对勾**

<a href="screenshots/03-enable-extensions.jpg"><img src="screenshots/03-enable-extensions.jpg" width="260" alt="打开这两项开关，再点右上角蓝色对勾"></a>

### 4. 允许增强扩展访问需要保护的网站

返回网页后，再次打开页面菜单，点击 Ad Blocker Safari Companion（图中带橙色感叹号的条目）。出现访问权限弹窗后，选择 Always Allow…（始终允许…），再选择访问范围。Always Allow on This Website 只允许当前网站；Always Allow on Every Website 允许所有网站。

> 按你的实际需要选择范围。仅允许当前网站时，增强功能只在该网站获得授权；选择 Allow for One Day（允许一天）是临时授权。

**录屏 00:31 · 再次打开页面菜单，点击本应用的增强扩展**

<a href="screenshots/04a-open-companion.jpg"><img src="screenshots/04a-open-companion.jpg" width="260" alt="再次打开页面菜单，点击本应用的增强扩展"></a>

**录屏 00:33 · 选择 Always Allow…（始终允许…）**

<a href="screenshots/04-allow-access.jpg"><img src="screenshots/04-allow-access.jpg" width="260" alt="选择 Always Allow…（始终允许…）"></a>

**录屏 00:36 · 按需要选择仅当前网站，或所有网站**

<a href="screenshots/05-access-scope.jpg"><img src="screenshots/05-access-scope.jpg" width="260" alt="按需要选择仅当前网站，或所有网站"></a>

### 5. 返回 App，下载并保存规则

点击首页 Update Now（立即更新）。更新开始后会显示下载、解析和保存进度，等待全部处理结束，再继续下一步。

> “下载完成”不等于整个更新完成：Save to System（保存到系统）仍在进行时，请继续等待。截图中的规则数量是这次录屏的示例，并非固定值。

**录屏 00:43.5 · 返回 App，点击 Update Now（立即更新）**

<a href="screenshots/06-update-rules.jpg"><img src="screenshots/06-update-rules.jpg" width="260" alt="返回 App，点击 Update Now（立即更新）"></a>

**录屏 01:22.5 · 等待下载、解析、保存到系统全部结束**

<a href="screenshots/07-wait-for-rules.jpg"><img src="screenshots/07-wait-for-rules.jpg" width="260" alt="等待下载、解析、保存到系统全部结束"></a>

### 6. 开启 App 内的保护开关

规则更新完成后回到 Protect（保护）首页，点击右侧红色电源按钮，等待状态切换。

> Safari 扩展开关和 App 内的保护开关都需要完成设置。不要反复点击正在切换中的按钮。

**录屏 01:25.5 · 点击右侧红色电源按钮开启保护**

<a href="screenshots/08-turn-on-protection.jpg"><img src="screenshots/08-turn-on-protection.jpg" width="260" alt="点击右侧红色电源按钮开启保护"></a>

### 7. 确认保护已开启

看到绿色盾牌，以及 Safari filtering is active（Safari 过滤已启用）等开启提示后，说明 App 此时已进入保护状态。

> 如果仍未开启，请重新检查两个 Safari 扩展开关、规则更新是否完成，并返回 App 重新检测。状态暂时未知不等于开关一定关闭。

**录屏 01:28.5 · 绿色盾牌与 Safari filtering is active 表示此处已开启**

<a href="screenshots/09-protection-ready.jpg"><img src="screenshots/09-protection-ready.jpg" width="260" alt="绿色盾牌与 Safari filtering is active 表示此处已开启"></a>

### 8. 回到 Safari，刷新网页

回到原来的 Safari 网页，点击地址栏上的刷新按钮。继续浏览即可，不需要一直把 App 放在前台。

> 录屏展示了该网页刷新后的画面。不同网站的拦截效果有所不同；本引导不代表其他 App 内的广告也会被拦截。

**录屏 01:44 · 回到 Safari，点击刷新重新载入网页**

<a href="screenshots/10-refresh-safari.jpg"><img src="screenshots/10-refresh-safari.jpg" width="260" alt="回到 Safari，点击刷新重新载入网页"></a>

## 完成检查

- Safari 中本应用的扩展已经开启。
- 规则下载、解析、保存到系统全部完成。
- App 首页显示保护已开启，然后返回 Safari 刷新网页。

## 素材说明

来源：用户提供的 `ScreenRecording_12-03-2026 16-10-09_1.MP4`，时长约 1 分 46 秒。完整录屏未上传，只提交关键画面的截图和步骤数据。截图等比例缩放为 708 像素宽并压缩为 JPEG，未改变开关或状态。页面中的示例网站无需访问，用户可以用任意普通网页完成开启操作。
