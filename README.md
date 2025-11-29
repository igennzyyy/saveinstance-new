# UniversalSynSaveInstance - Enhanced Edition

<div align="center">

![Roblox](https://img.shields.io/badge/Roblox-000000?style=for-the-badge&logo=roblox&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A powerful Roblox game saving tool that preserves the complete game structure, including terrain data and original script sources.

[Features](#features) • [Installation](#installation) • [Usage](#usage) • [Options](#options) • [Troubleshooting](#troubleshooting)

</div>

---

## 🎯 Features

### ✨ Enhanced Capabilities
- **Original Script Preservation**: Automatically saves original, unobfuscated scripts instead of bytecode
- **Terrain Copy**: Full terrain data preservation and export functionality
- **Complete Game Backup**: Saves the entire game structure including all assets
- **Multi-Format Export**: Support for `.rbxlx` (place files) and `.rbxmx` (model files)
- **Intelligent Script Recovery**: Attempts to recover original scripts from LinkedSource

### 🚀 Advanced Options
- **DecompileJobless Mode**: Save already decompiled scripts without recompiling
- **Custom Timeout**: Adjustable decompilation timeout settings
- **Binary Bytecode Support**: Optional bytecode saving alongside original source
- **Smart Caching**: Efficient script caching system
- **SafeMode**: Prevents detection in protected environments

### 🔒 Data Protection
- **Anonymous Mode**: Remove personal information from saved files
- **Selective Ignoring**: Exclude specific classes or instances from saving
- **Property Filtering**: Choose which properties to include
- **Default Property Omission**: Automatically skip default property values

---

## 📦 Installation

### Method 1: Direct Script Loading
```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true), "saveinstance")()
```

### Method 2: Copy & Paste
1. Download `saveinstance.luau`
2. Paste into your executor's script editor
3. Run the script

---

## 🎮 Basic Usage

### Quick Start
```lua
-- Simple save with default options
saveinstance()

-- Save with custom timeout
saveinstance({ timeout = 20 })

-- Save as model
saveinstance({ Object = workspace.MyModel, IsModel = true })
```

### Advanced Usage
```lua
local options = {
    -- Script Options
    SaveOriginalScripts = true,      -- Save original code instead of decompiled
    SaveBytecode = false,            -- Include bytecode in output
    timeout = 15,                    -- Decompilation timeout (seconds)
    
    -- Terrain Options
    CopyTerrain = true,              -- Include terrain data
    
    -- Mode Selection
    mode = "optimized",              -- "optimized", "full", "scripts"
    
    -- File Management
    FilePath = "MyGame",             -- Custom filename
    AvoidFileOverwrite = true,       -- Don't overwrite existing files
    
    -- Safety Features
    SafeMode = true,                 -- Prevents detection
    AntiIdle = true,                 -- Prevents idle timeout
    
    -- Output
    ShowStatus = true,               -- Display progress
}

saveinstance(options)
```

---

## ⚙️ Configuration Options

### Script Handling
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `SaveOriginalScripts` | boolean | `true` | Save original source code instead of decompiled/bytecode |
| `CopyTerrain` | boolean | `true` | Copy terrain data from workspace |
| `SaveBytecode` | boolean | `false` | Include bytecode in output files |
| `noscripts` | boolean | `false` | Skip script decompilation entirely |
| `timeout` | number | `10` | Decompilation timeout in seconds |
| `DecompileJobless` | boolean | `false` | Use cached decompilation results |

### File Operations
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `FilePath` | string | `false` | Custom output filename (no extension) |
| `mode` | string | `"optimized"` | Save mode: "full", "optimized", or "scripts" |
| `AvoidFileOverwrite` | boolean | `true` | Prevent overwriting existing files |
| `IsModel` | boolean | `false` | Save as model (.rbxmx) instead of place |

### Safety & Security
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `SafeMode` | boolean | `false` | Kick player before saving to avoid detection |
| `AntiIdle` | boolean | `true` | Prevent idle timeout during save |
| `Anonymous` | boolean/table | `false` | Remove personal info (name, UserId) |
| `IgnoreNotArchivable` | boolean | `true` | Save non-archivable instances |

### Filtering & Selection
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `IgnoreDefaultProperties` | boolean | `true` | Skip default property values |
| `IgnoreList` | table | `{CoreGui, CorePackages}` | Classes/instances to exclude |
| `DecompileIgnore` | table | `{TextChatService}` | Scripts to skip decompiling |
| `ExtraInstances` | table | `{}` | Additional instances to save |

---

## 💡 Usage Examples

### Save Game with Original Scripts
```lua
saveinstance({
    SaveOriginalScripts = true,
    CopyTerrain = true,
    timeout = 20,
    mode = "full"
})
```

### Extract Only Scripts
```lua
saveinstance({
    mode = "scripts",
    SaveOriginalScripts = true,
    FilePath = "GameScripts"
})
```

### Safe Backup
```lua
saveinstance({
    SafeMode = true,
    AntiIdle = true,
    AvoidFileOverwrite = true,
    Anonymous = true
})
```

### Custom Asset Saving
```lua
saveinstance({
    Object = workspace:FindFirstChild("Assets"),
    IsModel = true,
    IgnoreDefaultProperties = true,
    FilePath = "GameAssets"
})
```

---

## 🐛 Troubleshooting

### Common Issues

#### "Decompiling is disabled" appears in scripts
**Solution**: Ensure your executor supports decompilation. If not, set `SaveOriginalScripts = true` to use LinkedSource.

#### File corruption or incomplete save
**Solution**: Enable debug mode:
```lua
saveinstance({ __DEBUG_MODE = true })
```

#### Scripts not saving properly
**Solution**: Try with original scripts mode:
```lua
saveinstance({ SaveOriginalScripts = true, timeout = 15 })
```

#### Memory errors during save
**Solution**: Use alternative writefile method:
```lua
saveinstance({ AlternativeWritefile = true })
```

### Platform-Specific Notes

- **Solara**: `TreatUnionsAsParts` and `IgnoreSpecialProperties` enabled by default
- **Fluxus/Delta**: `IgnoreSpecialProperties` enabled to prevent crashes
- **Velocity**: Automatic HTTP timeout handling

---

## 📋 Advanced Options

### NilInstances Mode
Save instances that aren't parented:
```lua
saveinstance({
    NilInstances = true,
    NilInstancesFixes = {
        Animator = Instance.new("AnimationController"),
    }
})
```

### Player Isolation
```lua
saveinstance({
    IsolateLocalPlayer = true,
    IsolateLocalPlayerCharacter = true,
    RemovePlayerCharacters = true
})
```

### Callback Function
Process data instead of writing to file:
```lua
saveinstance({
    Callback = function(data)
        print("Saving complete! Size: " .. #data .. " bytes")
    end
})
```

---

## 📝 API Reference

### Function Signature
```lua
synsaveinstance(CustomOptions, CustomOptions2)
```

### Parameters
- `CustomOptions` (table|Instance|{Instance}): Configuration table or instance to save
- `CustomOptions2` (table, optional): Additional options if first parameter is an instance

### Return Value
- `void` - Returns nothing, data saved to file or callback

---

## 🤝 Contributing

Found a bug or have a feature request? Please open an issue!

### Reporting Issues
Include:
- Executor name and version
- Roblox client version
- Steps to reproduce
- Error message/logs
- Debug output (if available)

---

## ⚠️ Disclaimer

This tool is provided for educational and personal backup purposes only. Users are responsible for:
- Compliance with Roblox Terms of Service
- Respecting intellectual property rights
- Legal use of saved game data
- Game creator's policies regarding game backups

**Use responsibly and ethically.**

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Credits

- **Original Author**: Created by the community
- **Enhanced Version**: Improved terrain copying and original script preservation
- **Contributors**: All community members who reported bugs and suggested features

---

## 📞 Support

- **Discord**: [Join Community](https://discord.gg/wx4ThpAsmw)
- **Issues**: GitHub Issues
- **Documentation**: See README.md and inline comments

---

<div align="center">

**⭐ If you found this useful, please consider giving it a star!**

Made with ❤️ for the Roblox community

</div>
