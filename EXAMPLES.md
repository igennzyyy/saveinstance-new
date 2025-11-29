# Usage Examples

Comprehensive examples for using UniversalSynSaveInstance in different scenarios.

## Table of Contents

- [Basic Examples](#basic-examples)
- [Advanced Scenarios](#advanced-scenarios)
- [Mode Comparisons](#mode-comparisons)
- [Executor-Specific Examples](#executor-specific-examples)
- [Troubleshooting Examples](#troubleshooting-examples)

---

## Basic Examples

### Example 1: Simple Game Save

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

-- Save with default options
saveinstance()
```

**Result:**
- Saves entire game in optimized mode
- Original scripts preserved
- Terrain data included
- Output: `place [ID].rbxlx`

---

### Example 2: Save with Custom Filename

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    FilePath = "MyFirstBackup"
})
```

**Result:**
- Output: `MyFirstBackup.rbxlx`
- Saved to executor's default location

---

### Example 3: Quick Script-Only Save

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    mode = "scripts",
    FilePath = "GameScripts"
})
```

**Result:**
- Only scripts saved
- Smaller file size
- Faster process
- Output: `GameScripts.rbxlx`

---

## Advanced Scenarios

### Scenario 1: Full Game Backup with All Features

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

local options = {
    -- Script handling
    SaveOriginalScripts = true,      -- Save original, unobfuscated code
    SaveBytecode = false,             -- Don't include bytecode
    
    -- Terrain
    CopyTerrain = true,               -- Include terrain voxels
    
    -- Mode
    mode = "full",                    -- Save absolutely everything
    
    -- File management
    FilePath = "FullBackup",
    AvoidFileOverwrite = true,        -- Auto-increment if exists
    
    -- Decompilation
    timeout = 20,                     -- Allow 20 seconds per script
    
    -- Safety
    SafeMode = true,                  -- Disconnect before saving
    AntiIdle = true,                  -- Prevent idle kick
    
    -- Display
    ShowStatus = true,                -- Show progress bar
    ReadMe = true                     -- Include README in output
}

saveinstance(options)
```

**Best For:**
- Complete game preservation
- Archive/backup purposes
- Maximum quality saves

---

### Scenario 2: Fast Production Save

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    mode = "optimized",
    timeout = 5,                      -- Fast decompilation
    DecompileJobless = true,          -- Use cache
    ShowStatus = true,
    FilePath = "QuickBackup"
})
```

**Best For:**
- Quick backups during development
- Frequent saves
- When speed matters more than completeness

---

### Scenario 3: Undetectable Save

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    SafeMode = true,                  -- Automatically kicks before saving
    Anonymous = true,                 -- Remove player info
    IgnoreNotArchivable = true,      -- Save everything possible
    FilePath = "SecureBackup"
})
```

**Best For:**
- Avoiding detection
- Protected games
- Privacy-sensitive saves

---

### Scenario 4: Development Iteration

```lua
-- Persistent function for quick iteration
local function quickSave(name)
    local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
    
    saveinstance({
        mode = "optimized",
        SaveOriginalScripts = true,
        CopyTerrain = true,
        FilePath = name or "dev_backup",
        AvoidFileOverwrite = true,
        timeout = 10
    })
end

-- Usage:
quickSave("Iteration_1")
-- ... make changes ...
quickSave("Iteration_2")
-- ... make more changes ...
quickSave("Iteration_3")
```

**Best For:**
- During development
- Iterative backups
- Version control

---

### Scenario 5: Model Export

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

-- Get the part you want to export
local modelToSave = workspace.SpecialBuild

saveinstance({
    Object = modelToSave,             -- Save only this part
    IsModel = true,                   -- Export as .rbxmx
    FilePath = "SpecialBuild",
    IgnoreDefaultProperties = true
})
```

**Result:**
- Output: `SpecialBuild.rbxmx`
- Can be dragged into any game

---

### Scenario 6: Data Collection

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

-- Save multiple versions for analysis
local baseTime = os.time()

for i = 1, 5 do
    saveinstance({
        mode = "optimized",
        FilePath = "Backup_" .. i .. "_" .. baseTime,
        timeout = 10,
        noscripts = true              -- Skip decompilation for speed
    })
    
    if i < 5 then
        wait(10)                      -- Wait between saves
    end
end
```

**Best For:**
- Data analysis
- Comparative backups
- Performance testing

---

## Mode Comparisons

### Full Mode
```lua
saveinstance({ mode = "full" })
```
- **Saves:** Everything except server-only content
- **File Size:** Large (~50-500 MB)
- **Time:** Slowest
- **Best For:** Complete preservation

### Optimized Mode
```lua
saveinstance({ mode = "optimized" })
```
- **Saves:** Essential services and workspace
- **File Size:** Medium (~10-100 MB)
- **Time:** Medium
- **Best For:** Most use cases

### Scripts Mode
```lua
saveinstance({ mode = "scripts" })
```
- **Saves:** Only scripts and their paths
- **File Size:** Small (~1-50 MB)
- **Time:** Fast
- **Best For:** Script-only backups

### Custom Mode
```lua
saveinstance({ 
    mode = "invalid",                 -- Triggers custom mode
    ExtraInstances = { workspace.SpecialPart, workspace.Tools },
    IsModel = true
})
```
- **Saves:** Only specified instances
- **File Size:** Varies
- **Time:** Varies
- **Best For:** Selective saving

---

## Executor-Specific Examples

### Synapse X Example

```lua
-- Save game with Synapse X optimizations
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    SaveOriginalScripts = true,
    CopyTerrain = true,
    timeout = 15,
    FilePath = "SynapseBackup"
})
```

### Arceus X Example

```lua
-- Arceus X version
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    mode = "optimized",
    SaveOriginalScripts = true,
    timeout = 10,
    ShowStatus = true
})
```

### Fluxus Example

```lua
-- Fluxus specific (gethiddenproperty may cause issues)
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    IgnoreSpecialProperties = true,   -- Prevent crashes on Fluxus
    SaveOriginalScripts = true,
    timeout = 10
})
```

### Delta Example

```lua
-- Delta version (limited features)
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    SaveBytecode = false,             -- Delta has limited bytecode support
    SaveOriginalScripts = true,
    mode = "optimized"
})
```

---

## Troubleshooting Examples

### Problem: Crashes During Save

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

-- Try these options:
saveinstance({
    IgnoreSpecialProperties = true,   -- Disable gethiddenproperty
    AlternativeWritefile = true,      -- Use alternative write method
    IgnoreNotArchivable = true,       -- Ignore non-archivable
    __DEBUG_MODE = true               -- Show what's happening
})
```

### Problem: File Takes Too Long

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    mode = "optimized",               -- Don't save everything
    timeout = 3,                      -- Faster timeout
    DecompileJobless = true,          -- Use cache
    noscripts = false                 -- Decompile scripts normally
})
```

### Problem: Memory Errors

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    AlternativeWritefile = true,      -- Split output into chunks
    SaveCacheInterval = 50000,        -- Smaller cache intervals
    IgnoreSharedStrings = true,       -- Don't use shared strings
    __DEBUG_MODE = true
})
```

### Problem: Scripts Aren't Decompiling

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    SaveOriginalScripts = true,       -- Try original source first
    DecompileJobless = true,          -- Check cache
    noscripts = false,                -- Don't skip decompilation
    timeout = 20,                     -- More time for decompilation
    __DEBUG_MODE = true               -- Debug output
})
```

---

## Real-World Scenarios

### Scenario A: Indie Game Creator Workflow

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

-- Daily backup workflow
local dayOfWeek = os.date("%A")
local timestamp = os.date("%H-%M-%S")

saveinstance({
    mode = "full",
    FilePath = "GameBackup_" .. dayOfWeek .. "_" .. timestamp,
    SaveOriginalScripts = true,
    CopyTerrain = true,
    AvoidFileOverwrite = true,
    ReadMe = true
})

print("✓ Backup complete!")
```

### Scenario B: Game Analysis & Study

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

-- Save for study purposes
saveinstance({
    mode = "optimized",
    SaveOriginalScripts = true,      -- Keep original code readable
    IgnoreDefaultProperties = true,   -- Reduce file size
    FilePath = "GameStudy",
    __DEBUG_MODE = true
})
```

### Scenario C: Disaster Recovery

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

-- Maximum safety backup
saveinstance({
    mode = "full",
    SafeMode = true,                  -- Don't risk detection
    AntiIdle = true,
    SaveOriginalScripts = true,
    CopyTerrain = true,
    AvoidFileOverwrite = true,
    FilePath = "EmergencyBackup_" .. os.time()
})
```

---

## Tips & Tricks

### Tip 1: Create a Function for Repeated Use

```lua
local function backupGame(name, fullBackup)
    local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
    
    saveinstance({
        mode = fullBackup and "full" or "optimized",
        SaveOriginalScripts = true,
        CopyTerrain = true,
        FilePath = name,
        ShowStatus = true
    })
end

-- Usage:
backupGame("QuickBackup")
backupGame("FullBackup", true)
```

### Tip 2: Conditional Backup

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

local options = {
    SaveOriginalScripts = true,
    CopyTerrain = true
}

-- Add options based on conditions
if game:GetService("RunService"):IsStudio() then
    options.IgnoreDefaultProperties = false  -- Save more in studio
else
    options.mode = "optimized"               -- Save less in-game
end

saveinstance(options)
```

### Tip 3: Version Numbering

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

local version = 1
local baseFileName = "GameBackup_v"

saveinstance({
    FilePath = baseFileName .. version,
    AvoidFileOverwrite = true,  -- Auto-increments: v1, v2, v3, etc.
    SaveOriginalScripts = true
})
```

---

**For more information, see:**
- [README.md](README.md) - Full documentation
- [INSTALLATION.md](INSTALLATION.md) - Installation guide
- [QUICKSTART.md](QUICKSTART.md) - Quick start guide

**Last Updated:** 2024-11-29 | **Version:** 2.0.0
