# RGB-D 相机视场角计算器

一个单文件网页小工具：输入深度相机的水平 / 垂直视场角与分辨率，实时计算对角视场角、指定距离处的覆盖范围、等效焦距和单像素 footprint（画面中心处一个像素在目标平面上对应的实际尺寸）。

## 功能

- 内置预设：RealSense D435 / D435i、RealSense D455、Azure Kinect（NFOV / WFOV）、Orbbec Gemini 2、Orbbec Astra 2
- 自定义水平 / 垂直视场角、分辨率与目标距离，全部即时计算
- 输出覆盖宽 × 高、对角视场角 DFOV、对角覆盖、等效焦距 fx / fy、mm/px
- 俯视 / 侧视示意图与常用距离覆盖速查表

## 使用

直接用浏览器打开 `index.html`，或起一个静态服务器：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 公式

- 覆盖宽 W = 2 · d · tan(HFOV / 2)，覆盖高 H = 2 · d · tan(VFOV / 2)
- fx = (宽px / 2) / tan(HFOV / 2)，fy = (高px / 2) / tan(VFOV / 2)
- 针孔模型近似，未计镜头畸变；广角相机边缘的实际覆盖会与计算值有偏差

## 作者

hopeiself · 机器人视觉方向。用于 RGB-D 相机选型与 SLAM 传感器配置核对。
