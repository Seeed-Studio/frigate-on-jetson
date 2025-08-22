# Frigate 枪支检测 - Jetson 版

这是 Frigate 的专业安全监控版本，专为 NVIDIA Jetson 设备上的**安全监控应用**而设计。本项目集成了专门用于枪支检测的定制训练 YOLOv4-tiny 模型，以增强安全监控能力。

> **⚠️ 安全声明**: 此工具仅用于防御性安全目的，包括在授权环境中进行监控、威胁检测和安全监控。

## 主要特性

- **定制枪支检测模型**: 专门优化的 YOLOv4-tiny-288 枪支检测模型
- **一键安装**: 适用于 Jetson Ubuntu 22 + JetPack 6.x 的自动化安装脚本
- **硬件加速**: 针对 Jetson 平台的完整 TensorRT 优化
- **实时处理**: 为实时视频流分析而优化
- **Docker 集成**: 容器化部署便于管理

## 快速开始

### 系统要求

- NVIDIA Jetson 设备 (Nano, Xavier, Orin 系列)
- Ubuntu 22.04 + JetPack 6.x
- 互联网连接用于模型下载

### 安装方法

运行一键安装脚本:

```bash
curl -sSL https://raw.githubusercontent.com/Seeed-Studio/frigate-on-jetson/main/install.sh | bash
```

或手动克隆运行:

```bash
git clone https://github.com/Seeed-Studio/frigate-on-jetson.git
cd frigate-on-jetson
chmod +x install.sh
./install.sh
```

### 访问 Frigate

安装完成后，通过以下地址访问:

- **Web 界面**: `http://your-jetson-ip:5000`

## 技术详情

### 模型规格

- **模型**: YOLOv4-tiny-288_gun_v3
- **输入分辨率**: 288x288
- **检测类别**: 人员 (0), 枪支 (1)
- **检测阈值**: 0.3
- **框架**: TensorRT 优化

### 关键修改

1. **定制模型集成** (`download_yolo.sh:126-134`)
   - 下载专门的枪支检测模型
   - 配置模型路径和参数

2. **Docker 环境** (`docker-compose.yaml:5`)
   - 设置 `YOLO_MODELS=yolov4-tiny-288_gun_v3`
   - 挂载定制下载脚本

3. **配置文件** (`config/config.yml:19-22`)
   - TensorRT 模型路径配置
   - 枪支检测的定制标签映射

## 应用场景

- **安全监控**: 安全区域的自动威胁检测
- **访问控制**: 入口点的增强安全检查
- **周界防护**: 限制区域监控
- **事件响应**: 安保人员实时警报

## 贡献指南

欢迎贡献代码！请确保所有贡献都符合防御性安全应用要求。

1. Fork 项目仓库
2. 创建功能分支
3. 提交详细描述的拉取请求

## 许可证

本项目仅用于教育和防御性安全目的。商业使用需要适当的许可证并遵守当地法规。

## 负责任使用

本软件仅用于合法的安全应用。用户有责任：

- 遵守当地法律法规
- 获得监控活动的适当许可
- 以道德和负责任的方式使用技术

---

**代码仓库**: <https://github.com/Seeed-Studio/frigate-on-jetson>

**问题反馈**: <https://github.com/Seeed-Studio/frigate-on-jetson/issues>

**文档**: 详细设置请参考frigate文档 <https://docs.frigate.video/configuration/reference>
