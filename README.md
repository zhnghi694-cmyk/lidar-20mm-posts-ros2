# 20 mm 铝型材立柱实车数据

车辆驻停采集，采用 ROS 2 Humble 和 RoboSense RS-Helios-16P 配置。九组实验覆盖三个距离及三种工况，稳定窗口共 **1,998 对**同时间戳点云与扫描。

**[下载完整数据（845 MB）](https://github.com/zhnghi694-cmyk/lidar-20mm-posts-ros2/releases/download/v1.0.0/posts-20mm-full.zip) · [下载轻量预览（11.8 MB）](https://github.com/zhnghi694-cmyk/lidar-20mm-posts-ros2/releases/download/v1.0.0/posts-20mm-preview.zip)**

[交接说明](交接说明.md) · [九组尺量与质检表](九组尺量与质检.csv) · [雷达位置表](雷达位置表.csv) · [压缩包校验值](SHA256SUMS.txt)

![九组实车扫描对照](九组扫描对照.png)

## 下载与回放

- **posts-20mm-full.zip**（845 MB）包含全部九组 ROS 2 SQLite3 录包、现场照片、雷达安装参数、尺量与质检表、配置和时间戳索引。
- **posts-20mm-preview.zip**（11.8 MB）用于先看扫描对照图、照片及质检记录。原始录包在完整包中。

解压后从 `交接说明.md` 开始，运行 `sha256sum -c SHA256SUMS` 验证文件。完整包可用 `ros2 bag info bags/E01` 查看话题。

| 标称档位 | 双柱 | 车右柱遮挡 | 仅背景 |
|---|---|---|---|
| 0.5 m | E01 · 225 对 | E02 · 226 对 | E03 · 225 对 |
| 1.0 m | E04 · 216 对 | E05 · 225 对 | E06_r2 · 221 对 |
| 1.5 m | E07_r2 · 226 对 | E08 · 216 对 | E09 · 218 对 |

录制话题为 `/rslidar_points`、`/scan`、`/imu/data`、`/tf_static`。E06 与 E07 选用复测包。E06_r2 稳定段含一次约 200 ms 的点云间隔。固定背景到雷达中心约 2,661 mm，由底盘前沿尺量 2,600 mm 加雷达中心回退量 61 mm 换算。柱后距按档位估读，左右使用同一约值。采集期间 can0 关闭，轮速缺失。雷达 Yaw 待独立标定。
