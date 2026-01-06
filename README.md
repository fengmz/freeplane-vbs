# Freeplane Launcher Script

This script is designed to launch the Freeplane application with the specified Java environment.

> **Note**: This project was generated with the assistance of AI.

[English README](README.md) | [中文 README](README_zh.md)

## Overview

The `freeplane.vbs` script automates the process of setting up the Java environment and launching Freeplane, a mind mapping application.

## Script Functionality

1. **Sets up Java environment** to use OpenJDK 22 (either system Java or Scoop-installed)
2. **Launches Freeplane** application from its installation directory
3. **Runs in hidden mode** to provide a clean user experience

## Dependencies

### 1. Scoop

- **Description**: A command-line installer for Windows

- **Purpose**: Used to install and manage Freeplane application

- **Installation**: 
  
  ```powershell
  Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://get.scoop.sh')
  ```

- **Freeplane Installation**:
  
  ```powershell
  scoop install freeplane
  ```

### 2. OpenJDK 22

- **Description**: Java Development Kit version 22

- **Purpose**: Required runtime environment for Freeplane

- **Installation via Scoop**:
  
  ```powershell
  scoop install openjdk22
  ```

## Usage

### Running the Script

1. **Double-click** the `freeplane.vbs` file

2. **Command line**: Run using cscript
   
   ```powershell
   cscript.exe freeplane.vbs
   ```

### Script Workflow

1. Creates a Windows Script Host shell object
2. Detects and validates system Java version
3. Gets the user's profile directory
4. Constructs the Freeplane installation path
5. Launches Freeplane using either system Java (if <= 22) or Scoop-installed OpenJDK 22
6. Cleans up resources

## Troubleshooting

### Common Issues

1. **Java not found**: Ensure Java is installed on your system
2. **OpenJDK 22 not available**: Install OpenJDK 22 via Scoop
3. **Freeplane not installed**: Install Freeplane via Scoop
4. **Permission issues**: Run the script as administrator if needed

### Error Messages

- If you see "Unable to access jarfile freeplanelauncher.jar", ensure Freeplane is installed in the correct directory
- If you see Java errors, verify Java installation

## Configuration

The script is configured to:

- Use OpenJDK 22 (either system Java or Scoop-installed)
- Launch Freeplane from `%USERPROFILE%\scoop\apps\freeplane\current`
- Run commands in hidden mode

## File Structure

```
├── freeplane.vbs       # Main launcher script
├── README.md           # English documentation
├── README_zh.md        # Chinese documentation
└── LICENSE             # MIT License
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Version History

- **0.8** (2026-01-06): Initial version
  - Basic functionality
  - Hidden window execution
  - Java version detection
  - Freeplane launch automation