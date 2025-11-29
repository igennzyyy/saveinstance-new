# Installation & Setup Guide

Complete guide for installing and setting up UniversalSynSaveInstance.

## Table of Contents

- [System Requirements](#system-requirements)
- [Quick Start](#quick-start)
- [Installation Methods](#installation-methods)
- [Executor-Specific Setup](#executor-specific-setup)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

---

## System Requirements

### Minimum Requirements
- **Roblox Executor** (any modern executor with script support)
- **Luau Support** (most modern executors have this)
- **HttpGet Function** (for script recovery)
- **Writefile Function** (for file output)

### Recommended Features
- Script decompilation support
- `getscriptbytecode` function
- Full API access
- Efficient bytecode handling

### Supported Executors
- ✅ Synapse X
- ✅ Arceus X
- ✅ Oxygen U
- ✅ Delta
- ✅ Fluxus
- ✅ ScriptWare
- ✅ Wave
- ✅ Solara
- ✅ And most other modern executors

---

## Quick Start

### 1. Basic Installation (Copy & Paste)

```lua
-- Method 1: Direct HttpGet
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true), "saveinstance")()

-- Save the game
saveinstance()
```

### 2. First Run

```lua
-- Simple save with defaults
saveinstance({
    SaveOriginalScripts = true,
    CopyTerrain = true,
    timeout = 15
})
```

### 3. Find Output File

**Windows:**
- Check: `%localappdata%/Roblox/Logs/` (typical executor location)
- Or find in executor's default save folder

**Custom Location:**
```lua
saveinstance({
    FilePath = "C:/Users/YourName/Desktop/MyGame"
})
```

---

## Installation Methods

### Method 1: Direct Script Execution (Recommended)

**Step 1:** Copy the URL
```
https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau
```

**Step 2:** Execute in your executor
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
```

**Advantages:**
- Always up-to-date
- No manual updates needed
- Easy to share

### Method 2: Local File

**Step 1:** Download `saveinstance.luau`

**Step 2:** Save to your computer

**Step 3:** Load in executor
```lua
loadstring(readfile("C:/path/to/saveinstance.luau"))()
```

**Advantages:**
- Works offline
- No internet required
- Faster loading

### Method 3: Wrapper Script

Create a file named `loader.lua`:

```lua
local RepoURL = "https://raw.githubusercontent.com/yourusername/saveinstance-new/main/"
local scriptName = "saveinstance"

local saveinstance = loadstring(
    game:HttpGet(RepoURL .. scriptName .. ".luau", true), 
    scriptName
)()

-- Use it
saveinstance({
    SaveOriginalScripts = true,
    CopyTerrain = true,
    timeout = 20,
    FilePath = "MyBackup"
})

-- Check status
print("Save completed!")
```

---

## Executor-Specific Setup

### Synapse X

1. Open Synapse X executor
2. Navigate to "Scripts" tab
3. Paste the command:
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
```
4. Click "Execute"

### Arceus X

1. Open Arceus X
2. Go to "Script Hub" or paste manually
3. Execute:
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
```

### Fluxus

1. Open Fluxus
2. In script editor, paste:
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
```
3. Note: May need `IgnoreSpecialProperties = true`

### Delta

1. Open Delta
2. Paste script in console
3. Remember: Bytecode operations may be limited

### Oxygen U

1. Copy script to clipboard
2. Paste in Oxygen U editor
3. Run script

---

## Verification

### Check Installation Success

```lua
-- This should not error
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true), "saveinstance")()

-- If it executed, you're ready!
print("✓ Installation successful!")
```

### Verify Features

```lua
-- Test basic save
saveinstance({
    __DEBUG_MODE = true,  -- Enable debug output
    timeout = 5           -- Quick test
})
```

### Check File Output

After running saveinstance:

**Windows:**
```bash
# Look for .rbxlx or .rbxmx files
dir %localappdata%\Roblox\Logs\
```

**File Structure:**
- `place XXXXXXX.rbxlx` - Place file (full game)
- `model XXXXXXX.rbxmx` - Model file (instance)

---

## Troubleshooting

### Issue: "HttpGet is disabled"

**Solution:**
1. Enable HttpGet in executor settings
2. Use local file method instead
3. Try with VPN if blocked by ISP

### Issue: "Writefile is not available"

**Solution:**
```lua
-- Use callback instead
saveinstance({
    Callback = function(data)
        -- Data is ready but not written to file
        print("Data size: " .. #data .. " bytes")
    end
})
```

### Issue: "Decompiler not found"

**Solution:**
```lua
saveinstance({
    SaveOriginalScripts = true,  -- Use original source
    noscripts = false             -- Don't skip scripts
})
```

### Issue: File is corrupted

**Solution:**
```lua
saveinstance({
    IgnoreSpecialProperties = true,
    AlternativeWritefile = true,
    __DEBUG_MODE = true
})
```

### Issue: Game takes too long to save

**Solution:**
```lua
saveinstance({
    mode = "scripts",              -- Save only scripts
    -- OR
    mode = "optimized",            -- Save essentials
    timeout = 5,                   -- Faster decompilation
    DecompileJobless = true        -- Use cached results
})
```

### Issue: Memory errors during save

**Solution:**
```lua
saveinstance({
    AlternativeWritefile = true,   -- Split into segments
    SaveCacheInterval = 100000,    -- Adjust cache interval
    IgnoreSharedStrings = true
})
```

---

## Post-Installation

### First Use Checklist

- [ ] Script loaded successfully
- [ ] No error messages in console
- [ ] Output file created
- [ ] File opens in Studio without errors
- [ ] Game structure preserved
- [ ] Scripts readable and intact
- [ ] Terrain data (if applicable) present

### Recommended Settings

**For Maximum Compatibility:**
```lua
saveinstance({
    SaveOriginalScripts = true,
    CopyTerrain = true,
    timeout = 15,
    IgnoreDefaultProperties = true,
    AvoidFileOverwrite = true,
    ShowStatus = true
})
```

**For Speed:**
```lua
saveinstance({
    mode = "optimized",
    noscripts = false,
    timeout = 5,
    DecompileJobless = true
})
```

**For Safety:**
```lua
saveinstance({
    SafeMode = true,
    AntiIdle = true,
    AvoidFileOverwrite = true,
    Anonymous = true
})
```

---

## Getting Help

**Documentation:**
- [README.md](README.md) - Main documentation
- [CONTRIBUTING.md](CONTRIBUTING.md) - Contributing guide
- [CHANGELOG.md](CHANGELOG.md) - Version history

**Support Channels:**
- GitHub Issues
- Discord Community
- Executor-specific forums

---

## Next Steps

After successful installation:

1. **Read the Usage Guide**: Check README.md for detailed options
2. **Try Basic Save**: Run `saveinstance()` with default settings
3. **Explore Options**: Read about advanced configurations
4. **Report Issues**: If something doesn't work, open an issue on GitHub

---

**Last Updated:** 2024-11-29

**Version:** 2.0.0
