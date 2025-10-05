AI_BLUE Plugin User Guide
AI_BLUE Logo

Table of Contents
[Introduction](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/#introduction)
[Installation Guide](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/#installation-guide)
[Basic Configuration](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/#basic-configuration)
[Usage Guide](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/#usage-guide)
[Advanced Features](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/#advanced-features)
[Troubleshooting](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/#troubleshooting)
[Version Compatibility](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/#version-compatibility)
[Disclaimer and Dependencies](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Administrator/Documents/Unreal%20Projects/test4/Plugins/AI_BLUE/#disclaimer-and-dependencies)
Introduction
AI_BLUE is a powerful plugin designed for Unreal Engine that provides AI-powered blueprint generation and assistance. The plugin supports multiple Unreal Engine versions (5.5-5.6) .

Key Features:

AI-powered blueprint generation and assistance
Multi-model API support (OpenAI, Claude, Gemini, Qwen, GLM, SiliconFlow, etc.)
Multi-version support (UE 5.5 and 5.6)
Pre-compiled binaries for immediate use
Robust security features including runtime encryption and string obfuscation
Installation Guide
Installation Steps
Copy the entire AI_BLUEfolder to the Pluginsdirectory of your project or engine:

YourProject/
└── Plugins/
    └── AI_BLUE/
The plugin includes pre-compiled binaries supporting UE 5.5 and 5.6, no additional configuration required

Launch Unreal Engine Editor, the plugin will automatically detect and load the appropriate version

File Structure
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
Basic Configuration
AI_BLUE plugin is configured through configuration files, with the main configuration file located in the Config directory:

AI_BLUE.ini
This file contains the basic configuration of the plugin, including:

Active model providers
API key settings
Base URL configuration
Default model selection
UI settings
Debug options
Usage Guide
1. Launch the Plugin
Start the Unreal Engine Editor
Ensure the AI_BLUE plugin is enabled: Edit > Plugins > AI Tools > AI_BLUE
Restart the editor to apply changes (if needed)
2. Access the AI_BLUE Interface
Click the AI_BLUE 1759678947848button in the editor's top toolbar
Or access through the Window > AI Tools > AI_BLUE menu
3. Using the Chat Interface
Enter your request in the chat input box

Click the send button or press Enter to submit

The AI will generate a response displayed in the chat window

1759679009609

4. Blueprint Generation
Describe the blueprint functionality you want to create

provide step-by-step guidance

Follow the guidance to implement the blueprint in the Unreal Editor

1759679257194

Advanced Features
Multi-Model API Support
AI_BLUE supports multiple AI model providers. You can apply for corresponding API keys based on your needs. The plugin comes with free access to the GLM-4.5 large model, while also allowing you to switch between other models via the configuration file：

OpenAI (GPT-4, GPT-3.5)

Claude

Gemini

Qwen

GLM

SiliconFlow

1759679140163

Blueprint Library
AI_BLUE includes a preset blueprint library that can be used directly in your project:

Navigate to the Source/AI_BLUE_Blueprints/ directory
Browse the available blueprint templates
Use the paste function in the corresponding blueprint panel
Blueprint Save and Paste Functions
AI_BLUE provides convenient blueprint save and paste functionality to streamline your workflow:

Blueprint Save Function:

You can save blueprints from the blueprint editing panel using the save blueprint button
The blueprint will be automatically saved to your local blueprint library
Saved blueprints can be accessed and reused in future projects
1759679859734
Blueprint Paste Function:

Copy blueprint code from external sources or previously saved blueprints

Use the "Paste Blueprint" function in the AI_BLUE interface

The plugin will automatically parse and format the blueprint code

You can then directly implement the pasted blueprint in your Unreal Engine project

1759679890674

Usage Tips:

Saved blueprints are stored locally and persist across editor sessions
The paste function supports various blueprint code formats
You can organize saved blueprints by categories for better management
Use descriptive names when saving blueprints for easy identification
Troubleshooting
Plugin Fails to Load
Ensure you are using a compatible Unreal Engine version (5.5 or 5.6)
Verify that the binary files match your engine version
Run Scripts\ValidatePlugin.ps1 to check plugin integrity
API Connection Issues
Check if your API key is correctly set
Verify that your network connection is working
Confirm that firewall settings are not blocking API requests
Version Compatibility
The AI_BLUE plugin supports the following Unreal Engine versions:

✅ Unreal Engine 5.5.x
✅ Unreal Engine 5.6.x
Supported platforms:

✅ Windows 64-bit
⚠️ Mac (binaries not included)
⚠️ Linux (binaries not included)
Disclaimer and Dependencies
Required Plugin Dependencies
The AI_BLUE plugin requires the following Unreal Engine plugins to function properly:

Required Plugins:

EditorScriptingUtilities - Editor scripting tools (automatically enabled by the plugin)
Important Note: The EditorScriptingUtilities plugin is a necessary dependency for AI_BLUE to function properly. This plugin is available by default in Unreal Engine but may not be enabled. AI_BLUE will automatically enable this plugin when loading, but if you see related warnings on the product page or marketplace description, please ensure you manually enable the EditorScriptingUtilities plugin in your project, or clearly mention this dependency in the product description.

Core Module Dependencies:

Core, CoreUObject, Engine - Unreal Engine core modules
HTTP, Json, JsonUtilities - Network communication and data processing
UnrealEd, EditorWidgets, ToolMenus - Editor interface
Slate, SlateCore, UMG - User interface system
BlueprintGraph, KismetCompiler, Kismet - Blueprint system
PropertyEditor, ContentBrowser, AssetTools - Editor tools
Disclaimer
Plugin Compatibility: This plugin only supports Unreal Engine versions 5.5 and 5.6. Using it on other versions may cause unexpected issues.
Dependency Requirements: The plugin depends on multiple core Unreal Engine modules and the EditorScriptingUtilities plugin. If these dependencies are unavailable, the plugin may fail to load or function properly.
API Services: The plugin's AI functionality requires valid API keys and network connectivity. Users must obtain their own API keys for AI services (such as OpenAI, Claude, Gemini, etc.).
Data Security: When using AI features, please be mindful of protecting sensitive information and project data. The plugin transmits data over the network to AI service providers.
Performance Impact: Some plugin features may affect editor performance, especially when working with large projects or complex blueprints.