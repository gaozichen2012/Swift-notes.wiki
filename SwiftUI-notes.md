# SwiftUI
* 苹果基于Swift开发出的一套通用UI，SwiftUI 原生支持“动态字体”、“深色模式”、本地化和辅助功能
* SwiftUI在Xcode11中可以使用图形化界面拖拽，并实时在代码中更改
* SwiftUI支持所有苹果设备ios/pados/watch os
* 

# 相关资源
## SwiftUI官网首页（英文原版）
https://developer.apple.com/documentation/swiftui/
## SwiftUI官方开发教程（英文原版）
https://developer.apple.com/tutorials/swiftui/creating-and-combining-views
## SwiftUI官方开发教程（中文）
https://github.com/WillieWangWei/SwiftUI-Tutorials
## 哔哩视频1：用SwiftUI构建完整应用
https://www.bilibili.com/video/av64681507/
## 哔哩视频2：从零开发苹果手机App
https://www.bilibili.com/video/av61957676/
## 博客1：SwiftUI 的一些初步探索 (一)
https://onevcat.com/2019/06/swift-ui-firstlook/

# Views and Controls（视图和控件）
视图`Views `用于显示自定义的内容`content`，控件`Controls`负责处理用户交互。
视图`Views`包含文本`text`，图像`images`，形状`shapes`，自定义工程图`custom drawings`等。
## 视图和控件实现
* 控制视图的大小，位置和外观属性。
* 响应点击，手势和其他用户交互。
* 支持拖放操作。
* 自定义动画和过渡。
* 设置样式首选项和其他环境数据。

# Stack
使用`Stack`来组合和嵌入多个视图`Views`，让它们以水平、垂直或从后到前的顺序组合在一起。堆叠视图提供了不论是以栏或者以列为布局方式的集合视图。可以在另一个堆叠视图来嵌入一个堆叠视图
* Stack包括struct`VStack`、struct`HStack`、struct`ZStack`。其中VStack将视图垂直排列；HStack将视图水平排列；ZStack将视图叠加排列

# Lists and Scroll Views（列表和滚动视图）
列表和滚动视图包含struct`List`、protocol`DynamicViewContent`、protocol`Identifiable`、struct`ForEach`、struct`ScrollView`、enum`Axis`
## list
## DynamicViewContent
## Identifiable
## ForEach
## ScrollView
## Axis

# Container Views（容器视图）
容器视图包含struct`From`、struct`Group`、struct`GroupBox`、struct`Section`

# Spacers and Dividers（空格和分割线）
* Spacer()：是一个灵活的空间视图，它可以沿着包含堆栈布局的主轴进行扩展，从而实现不同尺寸屏幕自适应，在两个内容中间添加`Spacer()`
* padding():填充，给目标一些填充空间，不至于贴边

# asset catalog（资源目录）
* asset catalog是 iOS app 开发必不可少的组成部分。我们一般将图片存放其中，但其用途远不止于此。
![asset catalog截图](https://github.com/gaozichen2012/Swift-notes/blob/master/img/3-asset%20catalog.jpg)
* asset catalog是 Xcode 提供的项目资源管理工具，其核心理念在于：以设备特征（traits）为单位配置资源，包括但不限于图片，颜色，材质，数据。既让开发者免于代码配置资源的烦恼，也让苹果能够更好的控制 .ipa 包。
* asset catalog 本质是一个文件目录。