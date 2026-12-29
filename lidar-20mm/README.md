[返回交付目录](../)　/　雷达数据　·　[版本 v1.0.0](https://github.com/zhnghi694-cmyk/lidar-20mm-posts-ros2/releases/tag/v1.0.0)

# 20 mm 铝型材立柱实车雷达数据

车辆驻停采集，采用 ROS 2 Humble 和 RoboSense RS-Helios-16P 配置。九组实验覆盖三个距离及三种工况，稳定窗口共 **1,998 对**同时间戳点云与扫描。

| 下载 | 大小 | 内容 |
| --- | ---: | --- |
| **[完整交付包](https://github.com/zhnghi694-cmyk/lidar-20mm-posts-ros2/releases/download/v1.0.0/posts-20mm-full.zip)** | 845 MB | 九组 ROS 2 原始录包、照片、安装参数、配置、时间戳索引及质检记录 |
| [轻量预览包](https://github.com/zhnghi694-cmyk/lidar-20mm-posts-ros2/releases/download/v1.0.0/posts-20mm-preview.zip) | 11.8 MB | 扫描对照图、照片、配置及质检记录，省去原始录包 |

两个压缩包均托管在 GitHub Releases，选一个下载即可。可用 [SHA-256 校验值](SHA256SUMS.txt) 核对压缩包。解压后打开 `交接说明.md`，在解压目录运行 `sha256sum -c SHA256SUMS` 校验文件。完整包可用 `ros2 bag info bags/E01` 查看第一组话题。

## 在线查阅

- **交接与尺量**　[交接说明](交接说明.md) · [九组尺量与质检表](九组尺量与质检.csv) · [照片对应表](照片对应表.csv)
- **安装与朝向**　[雷达位置表](雷达位置表.csv) · [R18 核验记录](安装依据/R18核验.md) · [朝向复核](朝向复核.csv)
- **数据质量**　[九组校验](九组校验.csv) · [时间连续性](时间连续性.csv)

## 九组实验

| 标称档位 | 双柱 | 车右柱遮挡 | 仅背景 |
|---|---|---|---|
| 0.5 m | E01 · 225 对 | E02 · 226 对 | E03 · 225 对 |
| 1.0 m | E04 · 216 对 | E05 · 225 对 | E06_r2 · 221 对 |
| 1.5 m | E07_r2 · 226 对 | E08 · 216 对 | E09 · 218 对 |

录制话题为 `/rslidar_points`、`/scan`、`/imu/data`、`/tf_static`。E06 与 E07 选用复测包。E06_r2 稳定段含一次约 200 ms 的点云间隔。固定背景到雷达中心约 2,661 mm，由底盘前沿尺量 2,600 mm 加雷达中心回退量 61 mm 换算。柱后距按档位估读，左右使用同一约值。采集期间 can0 关闭，轮速缺失。雷达 Yaw 待独立标定。

![九组实车扫描对照](九组扫描对照.png)
