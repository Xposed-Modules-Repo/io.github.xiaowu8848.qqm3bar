# QQ M3 Bar

把 QQ 主界面的底部导航栏替换为 **Material Design 3（M3）** 导航栏。

- 容器 80dp，颜色 `surfaceContainer`
- 激活指示器 64×32dp 全圆角，颜色 `secondaryContainer`
- 图标 24dp，选中 `onSecondaryContainer`，未选中 `onSurfaceVariant`
- 标签 12sp，选中 `onSurface`，未选中 `onSurfaceVariant`
- 自动避让系统手势条

图标与文字**不重新绘制**，全部从 QQ 原生底栏读取；点击仍然走 QQ 原生 tab 选中逻辑，页面切换、返回栈等行为与原版一致。

## 使用

1. 安装下方 Release 里的 APK
2. 在 LSPatch / LSPosed 里启用本模块
3. 作用域勾选 QQ（`com.tencent.mobileqq`），TIM 理论上可用但未实测
4. QQ 需要是 LSPatch 修补过的包
5. 彻底杀掉 QQ 再启动

## 兼容性

已测宿主：**QQ 9.2.5**（`versionCode 11142`）

其他版本方向一致但类名可能变化；图标读取做了「已知字段名 + 类型兜底扫描」两级查找，读不到时用几何图形兜底，不会出现空白格子。

## 已知限制

- 没有配置界面，色彩跟随宿主主题，不提供手动取色
- 只替换主界面底栏，侧滑抽屉（`QQSettingMe`）未做 M3 化
- `QUIBadge` 红点数字暂未同步到底栏图标

## Source

源码：**https://github.com/xiaowu8848/QQM3Bar** （GPL-3.0）

本仓库只放模块清单文件与 Release 产物，不托管源码。
