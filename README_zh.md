# Freeplane 启动脚本

本脚本用于使用指定的 Java 环境启动 Freeplane 应用程序。

> **说明**：本项目是在 AI 辅助下生成的。

[English README](README.md) | [中文 README](README_zh.md)

## 概述

`freeplane.vbs` 脚本自动执行设置 Java 环境和启动 Freeplane（一款思维导图应用程序）的过程。

## 脚本功能

1. **设置 Java 环境**：使用 OpenJDK 22（系统 Java 或 Scoop 安装的）
2. **启动 Freeplane**：从安装目录启动 Freeplane 应用程序
3. **隐藏模式运行**：提供干净的用户体验

## 依赖项

### 1. Scoop

- **描述**：Windows 命令行安装工具

- **用途**：用于安装和管理 Freeplane 应用程序

- **安装方法**：
  
  ```powershell
  Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://get.scoop.sh')
  ```

- **安装 Freeplane**：
  
  ```powershell
  scoop install freeplane
  ```

### 2. OpenJDK 22

- **描述**：Java 开发工具包版本 22

- **用途**：Freeplane 所需的运行环境

- **通过 Scoop 安装**：
  
  ```powershell
  scoop install openjdk22
  ```

## 使用方法

### 运行脚本

1. **双击** `freeplane.vbs` 文件

2. **命令行**：使用 cscript 运行
   
   ```powershell
   cscript.exe freeplane.vbs
   ```

### 脚本工作流程

1. 创建 Windows Script Host 外壳对象
2. 检测和验证系统 Java 版本
3. 获取用户的配置文件目录
4. 构建 Freeplane 安装路径
5. 使用系统 Java（如果版本 <= 22）或 Scoop 安装的 OpenJDK 22 启动 Freeplane
6. 清理资源

## 故障排除

### 常见问题

1. **未找到 Java**：确保系统上已安装 Java
2. **OpenJDK 22 不可用**：通过 Scoop 安装 OpenJDK 22
3. **Freeplane 未安装**：通过 Scoop 安装 Freeplane
4. **权限问题**：如果需要，以管理员身份运行脚本

### 错误消息

- 如果看到 "Unable to access jarfile freeplanelauncher.jar"，确保 Freeplane 安装在正确的目录中
- 如果看到 Java 错误，验证 Java 安装

## 配置

脚本配置为：

- 使用 OpenJDK 22（系统 Java 或 Scoop 安装的）
- 从 `%USERPROFILE%\scoop\apps\freeplane\current` 启动 Freeplane
- 以隐藏模式运行命令

## 文件结构

```
├── freeplane.vbs       # 主启动脚本
├── README.md           # 英文文档
├── README_zh.md        # 中文文档
└── LICENSE             # MIT 许可证
```

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。

## 版本历史

- **0.8** (2026-01-06)：初始版本
  - 基本功能
  - 隐藏窗口执行
  - Java 版本检测
  - Freeplane 启动自动化