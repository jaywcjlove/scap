<p align="right">
  <a href="./CHANGELOG.md">English</a>
</p>
<!--rehype:style=float: right; bottom: -36px; position: relative;-->

更新日志
===

<a target="_blank" href="https://jaywcjlove.github.io/maslink/?id=6758053530" title="Scap for macOS">
<img alt="Scap AppStore" src="https://jaywcjlove.github.io/sb/download/macos.svg" height="51">
</a>

## [v1.17.0](https://github.com/jaywcjlove/scap/releases/tag/v1.17.0)

1. feat：添加中间控制点，支持将箭头弯曲成曲线。
2. feat：新增大箭头头部和长箭杆两种箭头样式，默认使用大箭头头部样式。
3. fix：显示截图覆盖层之前冻结桌面画面。
4. fix：修复滚轮缩放后拖动画布时画布位置跳动的问题。

## [v1.16.0](https://github.com/jaywcjlove/scap/releases/tag/v1.16.0)

1. 新功能：支持二维码颜色自定义配置
2. 新功能：增加截图内条形码识别能力
3. 修复：解决各类警告与兼容性问题
4. 重构：使用 ScreenCaptureKit 替换已废弃的 CGWindowListCreateImage

## [v1.15.0](https://github.com/jaywcjlove/scap/releases/tag/v1.15.0)

1. feat: 支持在设置中自定义提取截图水印的快捷键。
2. feat: 新增频域数字盲水印功能。
3. feat: 支持从剪贴板加载 WebP 格式图片。
4. fix: 修复图片保存失败的问题。

## [v1.14.0](https://github.com/jaywcjlove/scap/releases/tag/v1.14.0)

1. feat: 圆形和矩形支持颜色填充
2. fix: 修复选中图形设置颜色无效的问题
3. perf: 优化屏幕裁剪选区性能

## [v1.13.0](https://github.com/jaywcjlove/scap/releases/tag/v1.13.0)

1. 新功能：新增平滑圆角设置
2. 修复：修复截图文字识别失败问题

## [v1.12.0](https://github.com/jaywcjlove/scap/releases/tag/v1.12.0)

1. chore: 更新应用图标
2. fix: 背景图片无权限时弹出显示提示
3. fix: 修复菜单栏按钮图标出现时抖动问题

## [v1.11.0](https://github.com/jaywcjlove/scap/releases/tag/v1.11.0)

1. fix: 切换绘图工具时取消图形选中状态
2. fix: 修复截图OCR无法识别中文的问题
3. chore: 更新应用图标

## [v1.10.0](https://github.com/jaywcjlove/scap/releases/tag/v1.10.0)

1. feat: 状态栏菜单新增常用设置
2. feat: 新增截图阴影设置
3. fix: 修复截图OCR加载缓慢、卡死、识别失败

## [v1.9.0](https://github.com/jaywcjlove/scap/releases/tag/v1.9.0)

1. feat: 添加马克笔图标
2. feat: 添加马克笔工具
3. fix: 修复快捷键显示错误
4. fix: 截图选区标注后按ESC退出，标注残留问题

## [v1.8.0](https://github.com/jaywcjlove/scap/releases/tag/v1.8.0)

1. feat: 优化权限授权提示
2. perf: 优化画布导出流程，提升性能
3. fix: 修复选区缩放控制点被工具栏遮挡
4. fix: 修复状态栏菜单显示问题

## [v1.7.0](https://github.com/jaywcjlove/scap/releases/tag/v1.7.0)

1. 重构：优化命令菜单
2. 修复：工具栏位置显示异常问题
3. 修复：恢复截图选区拖动与大小调整功能

## [v1.6.0](https://github.com/jaywcjlove/scap/releases/tag/v1.6.0)

1. 新功能：支持选区内标注，用于快速截图
2. 修复：在macOS 27及以上系统正常显示菜单项SF符号图标

## [v1.5.0](https://github.com/jaywcjlove/scap/releases/tag/v1.5.0)

1. 修复：画布处于透明状态时依然能够响应鼠标点击事件
2. 修复：消除设置面板 Swift 并发隔离相关警告
3. 修复：拖动视图后重置缩放时避免程序崩溃

## [v1.4.0](https://github.com/jaywcjlove/scap/releases/tag/v1.4.0)

1. 新增：支持将图片拖放到主编辑窗口。
2. 新增：支持通过 Finder「打开方式」打开图片。
3. 新增：支持屏幕裁剪并复制到剪贴板，同时修复辅助参考线问题。
4. 优化：将绘图板入口调整到状态菜单中的「打开图片」上方。
5. 优化：移除通知名称中多余的 public 修饰符。
6. 性能优化：通过异步导出保持工具栏复制操作的响应速度。
7. 性能优化：后台加载缩略图，避免设置界面卡顿
8. 性能优化：截图后从内存中打开编辑器，提升打开速度
9. 修复：复制/保存时正确合成屏幕内容与标注内容。

## [v1.3.0](https://github.com/jaywcjlove/scap/releases/tag/v1.3.0)

1. feat: 优化背景图片选择功能
2. feat: 优化屏幕截图选区操作控件
3. feat: 工具栏新增撤销、重做按钮
4. feat: 支持自定义背景配置，优化绘图流畅度
5. feat: 新增图片阴影自定义调节项
6. feat: 新增社交角标外观设置
7. feat: 支持自定义社交角标尺寸
8. feat: 新增操作反馈音效自定义配置
9. fix: 修复多显示器截图与绘图面板焦点异常问题
10. fix: 修复从首页截图入口重复打开截图编辑器的问题
11. fix: 优化背景图片历史记录处理逻辑
12. fix: 优化截图交互逻辑与设置项展示效果
13. refactor: 完善多语言本地化与画布手势操作
14. refactor: 优化绘图工具包多语言适配与项目集成逻辑
15. refactor: 将绘图面板抽离封装为独立绘图工具包

## [v1.2.0](https://github.com/jaywcjlove/scap/releases/tag/v1.2.0)

1. feat: 在帮助菜单中添加翻译贡献链接
2. feat: 新增德语、繁体中文和法语支持
3. feat: 将截图操作移入“文件”菜单
4. feat: 新增截图 OCR 和二维码识别功能
5. perf: 支持 OCR 文本结果可编辑，并优化预览窗口和快捷键处理
6. fix: 修复画板导出背景、画布渲染及设置面板显示问题

## [v1.1.0](https://github.com/jaywcjlove/scap/releases/tag/v1.1.0)

1. feat: 尺寸设置增加数字显示。
2. feat: 添加文本标注功能。
3. feat: 添加韩语/日语支持。
4. feat: 添加状态栏菜单设置。
5. style: 允许窗口在运行时调整大小。
6. refactor: 添加自定义通知并优化截图处理逻辑。
7. fix: 修复初始化及图像清除逻辑问题。
8. fix: 修复选择模式下编辑文本的问题。
9. fix: 解决图片偶发无法打开的问题。
10. fix: 修复截图加载问题。
11. fix: 修复设置面板滚动溢出问题。
12. fix: 修复开启水印时默认显示水印设置的问题。
13. fix: 修正马赛克默认值。
14. fix: 修复快捷键显示问题。

## [v1.0.0](https://github.com/jaywcjlove/scap/releases/tag/v1.0.0)