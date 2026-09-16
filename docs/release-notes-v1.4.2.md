# Cadillac Wallpaper Desktop v1.4.2

当前受支持版本，修复放大图片时位置数值被固定限制的问题。

## 更新内容

- 取消上下/左右位置固定 `±1` 和 `±0.5` 限制。
- 根据图片尺寸、缩放、宽高比例和旋转角度动态计算移动范围。
- 放大后位置数值可超过 `1`，到图片真实边缘才停止。
- Flutter 预览和 Python 最终 `8960×1320` 渲染使用相同边缘约束。
- 通过 36 项自动化测试和动态边缘像素测试。

## 附件

- `CadillacPackager-windows-x64-v1.4.2.zip`：Windows x64 完整程序。
- `CadillacPackager-v1.4.2-portable-source.zip`：便携完整源码。
- `CadillacPackager-6-original-templates.zip`：六套原车模板单独合集。
