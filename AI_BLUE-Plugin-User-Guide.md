# AI_BLUE Plugin User Guide

![AI_BLUE Logo](Resources/Icon128.png)

## Table of Contents

- [Introduction](#introduction)
- [Installation Guide](#installation-guide)
- [Basic Configuration](#basic-configuration)
- [Usage Guide](#usage-guide)
- [Advanced Features](#advanced-features)
- [Troubleshooting](#troubleshooting)
- [Version Compatibility](#version-compatibility)
- [Disclaimer and Dependencies](#disclaimer-and-dependencies)

## Introduction

AI_BLUE is a powerful plugin designed for Unreal Engine that provides AI-powered blueprint generation and assistance. The plugin supports multiple Unreal Engine versions (5.5-5.6) .

Key Features:

- AI-powered blueprint generation and assistance
- Multi-model API support (OpenAI, Claude, Gemini, Qwen, GLM, SiliconFlow, etc.)
- Multi-version support (UE 5.5 and 5.6)
- Pre-compiled binaries for immediate use
- Robust security features including runtime encryption and string obfuscation

## Installation Guide

#### Installation Steps

1. Copy the entire `AI_BLUE`folder to the `Plugins`directory of your project or engine:

   ```
   YourProject/
   └── Plugins/
       └── AI_BLUE/
   ```
2. The plugin includes pre-compiled binaries supporting UE 5.5 and 5.6, no additional configuration required
3. Launch Unreal Engine Editor, the plugin will automatically detect and load the appropriate version

## File Structure

```
AI_BLUE/
├── AI_BLUE.uplugin                    # Plugin descriptor
├── FilterPlugin.ini                   # Plugin filter configuration
├── AI_BLUE_User_Guide.md             # User guide
├── Binaries/                         # Compiled binaries
│   └── Win64/
├── Config/                           # Configuration files
│   └── FilterPlugin.ini
├── Resources/                        # Resource files
│   ├── ButtonIcon_40x.png
│   └── Icon128.png
└── Source/                          # Source code
    └── AI_BLUE/
        ├── AI_BLUE.Build.cs         # Main build configuration
        ├── AI_BLUE.Build.UE55.cs    # UE5.5 specific build config
        ├── AI_BLUE.Build.UE56.cs    # UE5.6 specific build config
        ├── Private/                 # Private source files
        │   ├── AI_BLUE.cpp
        │   ├── AI_BLUEBPLibrary.cpp
        │   ├── AI_BLUECommands.cpp
        │   ├── AI_BLUEStyle.cpp
        │   └── UnifiedConfigReader.cpp
        ├── Public/                  # Public header files
        │   ├── AI_BLUE.h
        │   ├── AI_BLUEBPLibrary.h
        │   ├── AI_BLUECommands.h
        │   ├── AI_BLUEStyle.h
        │   └── UnifiedConfigReader.h
        └── AI_BLUE_Blueprints/      # Blueprint configuration files
            ├── AIBehaviorBlueprint.json
            ├── AIControllerBlueprint.json
            ├── AIPerceptionBlueprint.json
            ├── AIStateBlueprint.json
            ├── AnimationBlueprint.json
            ├── AudioBlueprint.json
            ├── CameraBlueprint.json
            ├── CharacterBlueprint.json
            ├── GameModeBlueprint.json
            ├── InputBlueprint.json
            ├── LevelBlueprint.json
            ├── LightingBlueprint.json
            ├── MaterialBlueprint.json
            ├── NetworkBlueprint.json
            ├── ParticleBlueprint.json
            ├── PhysicsBlueprint.json
            ├── PlayerControllerBlueprint.json
            ├── TriggerBasedLevelSwitchBlueprint.json
            ├── UIBlueprint.json
            └── WeaponBlueprint.json
```

## Basic Configuration

AI_BLUE plugin is configured through configuration files, with the main configuration file located in the `Config` directory:

#### AI_BLUE.ini

This file contains the basic configuration of the plugin, including:

- Active model providers
- API key settings
- Base URL configuration
- Default model selection
- UI settings
- Debug options

## Usage Guide

#### 1. Launch the Plugin

1. Start the Unreal Engine Editor
2. Ensure the AI_BLUE plugin is enabled: `Edit > Plugins > AI Tools > AI_BLUE`
3. Restart the editor to apply changes (if needed)

#### 2. Access the AI_BLUE Interface

- Click the `AI_BLUE` ![1759678947848](image/AI_BLUE_User_Guide/1759678947848.png)button in the editor's top toolbar
- Or access through the `Window > AI Tools > AI_BLUE` menu

#### 3. Using the Chat Interface

1. Enter your request in the chat input box
2. Click the send button or press Enter to submit
3. The AI will generate a response displayed in the chat window

   ![1759679009609](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/image/AI_BLUE_User_Guide/1759679009609.png)

#### 4. Blueprint Generation

1. Describe the blueprint functionality you want to create
2. provide step-by-step guidance
3. Follow the guidance to implement the blueprint in the Unreal Editor

   ![1759679257194](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/image/AI_BLUE_User_Guide/1759679257194.png)

## Advanced Features

#### Multi-Model API Support

AI_BLUE supports multiple AI model providers. You can apply for corresponding API keys based on your needs. The plugin comes with free access to the GLM-4.5 large model, while also allowing you to switch between other models via the configuration file：

- OpenAI (GPT-4, GPT-3.5)
- Claude
- Gemini
- Qwen
- GLM
- SiliconFlow

  ![1759679140163](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/image/AI_BLUE_User_Guide/1759679140163.png)

#### Blueprint Library

AI_BLUE includes a preset blueprint library that can be used directly in your project:

1. Navigate to the `Source/AI_BLUE_Blueprints/` directory
2. Browse the available blueprint templates
3. Use the paste function in the corresponding blueprint panel

#### Blueprint Save and Paste Functions

AI_BLUE provides convenient blueprint save and paste functionality to streamline your workflow:

**Blueprint Save Function:**

1. You can save blueprints from the blueprint editing panel using the save blueprint button
2. The blueprint will be automatically saved to your local blueprint library
3. Saved blueprints can be accessed and reused in future projects
   ![1759679859734](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/image/AI_BLUE_User_Guide/1759679859734.png)

**Blueprint Paste Function:**

1. Copy blueprint code from external sources or previously saved blueprints
2. Use the "Paste Blueprint" function in the AI_BLUE interface
3. The plugin will automatically parse and format the blueprint code
4. You can then directly implement the pasted blueprint in your Unreal Engine project

   ![1759679890674](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/image/AI_BLUE_User_Guide/1759679890674.png)

**Usage Tips:**

- Saved blueprints are stored locally and persist across editor sessions
- The paste function supports various blueprint code formats
- You can organize saved blueprints by categories for better management
- Use descriptive names when saving blueprints for easy identification

## Troubleshooting

#### Plugin Fails to Load

- Ensure you are using a compatible Unreal Engine version (5.5 or 5.6)
- Verify that the binary files match your engine version
- Run `Scripts\ValidatePlugin.ps1` to check plugin integrity

#### API Connection Issues

- Check if your API key is correctly set
- Verify that your network connection is working
- Confirm that firewall settings are not blocking API requests

## Version Compatibility

The AI_BLUE plugin supports the following Unreal Engine versions:

- ✅ Unreal Engine 5.5.x
- ✅ Unreal Engine 5.6.x

Supported platforms:

- ✅ Windows 64-bit
- ⚠️ Mac (binaries not included)
- ⚠️ Linux (binaries not included)

## Disclaimer and Dependencies

#### Required Plugin Dependencies

The AI_BLUE plugin requires the following Unreal Engine plugins to function properly:

**Required Plugins:**

- **EditorScriptingUtilities** - Editor scripting tools (automatically enabled by the plugin)

**Important Note:** The EditorScriptingUtilities plugin is a necessary dependency for AI_BLUE to function properly. This plugin is available by default in Unreal Engine but may not be enabled. AI_BLUE will automatically enable this plugin when loading, but if you see related warnings on the product page or marketplace description, please ensure you manually enable the EditorScriptingUtilities plugin in your project, or clearly mention this dependency in the product description.

**Core Module Dependencies:**

- Core, CoreUObject, Engine - Unreal Engine core modules
- HTTP, Json, JsonUtilities - Network communication and data processing
- UnrealEd, EditorWidgets, ToolMenus - Editor interface
- Slate, SlateCore, UMG - User interface system
- BlueprintGraph, KismetCompiler, Kismet - Blueprint system
- PropertyEditor, ContentBrowser, AssetTools - Editor tools

#### Disclaimer

1. **Plugin Compatibility**: This plugin only supports Unreal Engine versions 5.5 and 5.6. Using it on other versions may cause unexpected issues.
2. **Dependency Requirements**: The plugin depends on multiple core Unreal Engine modules and the EditorScriptingUtilities plugin. If these dependencies are unavailable, the plugin may fail to load or function properly.
3. **API Services**: The plugin's AI functionality requires valid API keys and network connectivity. Users must obtain their own API keys for AI services (such as OpenAI, Claude, Gemini, etc.).
4. **Data Security**: When using AI features, please be mindful of protecting sensitive information and project data. The plugin transmits data over the network to AI service providers.
5. **Performance Impact**: Some plugin features may affect editor performance, especially when working with large projects or complex blueprints.

---

# AI_BLUE 插件使用指南

![AI_BLUE Logo](Resources/Icon128.png)

## 目录

- [简介](#简介)
- [安装指南](#安装指南)
- [基本配置](#基本配置)
- [使用方法](#使用方法)
- [高级功能](#高级功能)
- [常见问题](#常见问题)
- [版本兼容性](#版本兼容性)
- [免责声明与依赖要求](#免责声明与依赖要求)

## 简介

AI_BLUE 是一款为虚幻引擎（Unreal Engine）设计的强大插件，提供AI驱动的蓝图生成和辅助功能。该插件支持多个虚幻引擎版本（5.5-5.6）。

主要特点：

- AI驱动的蓝图生成和辅助
- 多模型API支持（OpenAI、Claude、Gemini、Qwen、GLM、SiliconFlow等）
- 多版本支持（UE 5.5和5.6）
- 预编译二进制文件，即插即用
- 强大的安全功能，包括运行时加密和字符串混淆

## 安装指南

#### 安装步骤

1. 将整个 `AI_BLUE`文件夹复制到您项目或引擎的 `Plugins`目录中：

   ```
   YourProject/
   └── Plugins/
       └── AI_BLUE/
   ```
2. 插件已包含预编译的二进制文件，支持UE 5.5和5.6版本，无需额外配置
3. 启动虚幻引擎编辑器，插件将自动检测并加载适当的版本

## 文件结构

```
AI_BLUE/
├── AI_BLUE.uplugin                    # 插件描述文件
├── FilterPlugin.ini                   # 插件过滤配置
├── AI_BLUE_User_Guide.md             # 用户指南
├── Binaries/                         # 编译后的二进制文件
│   └── Win64/
├── Config/                           # 配置文件
│   └── FilterPlugin.ini
├── Resources/                        # 资源文件
│   ├── ButtonIcon_40x.png
│   └── Icon128.png
└── Source/                          # 源代码
    └── AI_BLUE/
        ├── AI_BLUE.Build.cs         # 主构建配置
        ├── AI_BLUE.Build.UE55.cs    # UE5.5专用构建配置
        ├── AI_BLUE.Build.UE56.cs    # UE5.6专用构建配置
        ├── Private/                 # 私有源文件
        │   ├── AI_BLUE.cpp
        │   ├── AI_BLUEBPLibrary.cpp
        │   ├── AI_BLUECommands.cpp
        │   ├── AI_BLUEStyle.cpp
        │   └── UnifiedConfigReader.cpp
        ├── Public/                  # 公共头文件
        │   ├── AI_BLUE.h
        │   ├── AI_BLUEBPLibrary.h
        │   ├── AI_BLUECommands.h
        │   ├── AI_BLUEStyle.h
        │   └── UnifiedConfigReader.h
        └── AI_BLUE_Blueprints/      # 蓝图配置文件
            ├── AIBehaviorBlueprint.json
            ├── AIControllerBlueprint.json
            ├── AIPerceptionBlueprint.json
            ├── AIStateBlueprint.json
            ├── AnimationBlueprint.json
            ├── AudioBlueprint.json
            ├── CameraBlueprint.json
            ├── CharacterBlueprint.json
            ├── GameModeBlueprint.json
            ├── InputBlueprint.json
            ├── LevelBlueprint.json
            ├── LightingBlueprint.json
            ├── MaterialBlueprint.json
            ├── NetworkBlueprint.json
            ├── ParticleBlueprint.json
            ├── PhysicsBlueprint.json
            ├── PlayerControllerBlueprint.json
            ├── TriggerBasedLevelSwitchBlueprint.json
            ├── UIBlueprint.json
            └── WeaponBlueprint.json
```

## 基本配置

AI_BLUE 插件通过配置文件进行设置，主要配置文件位于 `Config`目录中：

#### AI_BLUE.ini

此文件包含插件的基本配置，包括：

- 活动的模型提供商
- API密钥设置
- 基础URL配置
- 默认模型选择
- UI设置
- 调试选项

## 使用方法

#### 1. 启动插件

1. 启动虚幻引擎编辑器
2. 确保AI_BLUE插件已启用：`编辑 > 插件 > AI工具 > AI_BLUE`
3. 重启编辑器以应用更改（如果需要）

#### 2. 访问AI_BLUE界面

- 点击编辑器顶部工具栏中的 `AI_BLUE `![1759678947848](image/AI_BLUE_User_Guide/1759678947848.png)   按钮
- 或通过 `窗口 > AI工具 > AI_BLUE`菜单访问

#### 3. 使用聊天界面

1. 在聊天输入框中输入您的请求
2. 点击发送按钮或按Enter键提交请求
3. AI将生成响应并显示在聊天窗口中

   ![1759679009609](image/AI_BLUE_User_Guide/1759679009609.png)

#### 4. 蓝图生成

1. 描述您想要创建的蓝图功能
2. 提供分步指导
3. 按照指导在虚幻编辑器中实现蓝图

   ![1759679257194](image/AI_BLUE_User_Guide/1759679257194.png)

## 高级功能

#### 多模型API支持

AI_BLUE支持多种AI模型提供商，根据需要自行申请相应的api, 插件免费提供了GLM 4.5大模型，同时您可以在配置文件中切换：

- OpenAI (GPT-4, GPT-3.5)
- Claude
- Gemini
- Qwen
- GLM
- SiliconFlow

  ![1759679140163](image/AI_BLUE_User_Guide/1759679140163.png)

#### 蓝图库

AI_BLUE包含预设蓝图库，可以直接在项目中使用：

1. 导航至 `Source/AI_BLUE_Blueprints/`目录
2. 浏览可用的蓝图模板
3. 在相应的蓝图面板中通过粘贴功能使用

#### 蓝图保存和粘贴功能

AI_BLUE提供便捷的蓝图保存和粘贴功能，简化您的工作流程：

**蓝图保存功能：**

1. 您可以通过保存蓝图按钮保存蓝图编辑面板中的蓝图
2. 蓝图将自动保存到您的本地蓝图库中
3. 保存的蓝图可以在未来的项目中访问和重复使用

   ![1759679859734](image/AI_BLUE_User_Guide/1759679859734.png)

**蓝图粘贴功能：**

1. 从外部来源、蓝图库或之前保存的蓝图中复制蓝图代码
2. 在AI_BLUE界面中使用"粘贴蓝图"功能
3. 插件将自动解析和格式化蓝图代码
4. 然后您可以直接在虚幻引擎项目中实现粘贴的蓝图

   ![1759679890674](image/AI_BLUE_User_Guide/1759679890674.png)

**使用技巧：**

- 保存的蓝图存储在本地，在编辑器会话之间保持持久性
- 粘贴功能支持各种蓝图代码格式
- 您可以按类别组织保存的蓝图，便于管理
- 保存蓝图时使用描述性名称，便于识别

## 常见问题

#### 插件无法加载

- 确保您使用的是兼容的虚幻引擎版本（5.5或5.6）
- 验证二进制文件是否与您的引擎版本匹配
- 运行 `Scripts\ValidatePlugin.ps1`检查插件完整性

#### API连接问题

- 检查您的API密钥是否正确设置
- 验证网络连接是否正常
- 确认防火墙设置不会阻止API请求

## 版本兼容性

AI_BLUE插件支持以下虚幻引擎版本：

- ✅ 虚幻引擎 5.5.x
- ✅ 虚幻引擎 5.6.x

支持的平台：

- ✅ Windows 64位
- ⚠️ Mac（不包含二进制文件）
- ⚠️ Linux（不包含二进制文件）

## 免责声明与依赖要求

#### 必需的插件依赖

AI_BLUE插件需要以下虚幻引擎插件才能正常运行：

**必需插件：**

- **EditorScriptingUtilities** - 编辑器脚本工具（插件会自动启用）

**重要提示：** EditorScriptingUtilities插件是AI_BLUE正常运行的必要依赖。该插件在虚幻引擎中默认可用但可能未启用。AI_BLUE会在加载时自动启用此插件，但如果您在产品页面或市场描述中看到相关警告，请确保在项目中手动启用EditorScriptingUtilities插件，或在产品描述中明确说明此依赖关系。

**核心模块依赖：**

- Core, CoreUObject, Engine - 虚幻引擎核心模块
- HTTP, Json, JsonUtilities - 网络通信和数据处理
- UnrealEd, EditorWidgets, ToolMenus - 编辑器界面
- Slate, SlateCore, UMG - 用户界面系统
- BlueprintGraph, KismetCompiler, Kismet - 蓝图系统
- PropertyEditor, ContentBrowser, AssetTools - 编辑器工具

#### 免责声明

1. **插件兼容性**：本插件仅支持虚幻引擎5.5和5.6版本。在其他版本上使用可能导致不可预期的问题。
2. **依赖要求**：插件依赖虚幻引擎的多个核心模块和EditorScriptingUtilities插件。如果这些依赖不可用，插件可能无法正常加载或运行。
3. **API服务**：插件的AI功能需要有效的API密钥和网络连接。用户需要自行申请相应的AI服务API（如OpenAI、Claude、Gemini等）。
4. **数据安全**：用户在使用AI功能时，请注意保护敏感信息和项目数据。插件会通过网络发送数据到AI服务提供商。
5. **性能影响**：插件的某些功能可能会影响编辑器性能，特别是在处理大型项目或复杂蓝图时。

---

© 2025 JOHNJJ. All rights reserved.
