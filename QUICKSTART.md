# Quick Start Guide

Get started with UniversalSynSaveInstance in 5 minutes!

## ⚡ 30-Second Setup

```lua
-- Copy and paste this into your executor:
loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
```

Done! Your game is now being saved. 🎉

---

## 📦 What You'll Get

After running the script, you'll have:
- **Backup File**: Complete game structure saved as `.rbxlx` or `.rbxmx`
- **Scripts**: Original source code (not obfuscated!)
- **Terrain**: Terrain data preserved
- **Everything**: All instances, properties, and assets

---

## 🎯 Common Use Cases

### Save Entire Game (Recommended)
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
```

### Save With Custom Filename
```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
saveinstance({ FilePath = "MyGame" })
```

### Safe Mode (Won't Get You Kicked)
```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
saveinstance({ SafeMode = true })
```

### Save Only Scripts
```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
saveinstance({ mode = "scripts" })
```

### Fastest Save
```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
saveinstance({ mode = "optimized", timeout = 5 })
```

### With Debug Info (For Troubleshooting)
```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
saveinstance({ __DEBUG_MODE = true })
```

---

## 📂 Finding Your Files

### After Saving

Your files will be saved with names like:
- `place 12345678 Game Name.rbxlx` (full game)
- `place 12345678 (1).rbxlx` (if you save multiple times)

### Location

**Synapse X:** 
```
%localappdata%\Synapse\workspace\
```

**Arceus X:**
```
%localappdata%\Arceus X\
```

**Other Executors:**
Usually saved to executor's default folder or current directory.

### Custom Location (Windows)
```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()
saveinstance({ FilePath = "C:/Users/YourName/Desktop/MyGame" })
```

---

## ⚙️ Essential Options

| Option | Effect | Example |
|--------|--------|---------|
| `SaveOriginalScripts` | Save original code (default: true) | `SaveOriginalScripts = true` |
| `CopyTerrain` | Include terrain (default: true) | `CopyTerrain = true` |
| `SafeMode` | Won't get you kicked | `SafeMode = true` |
| `FilePath` | Custom filename | `FilePath = "MyGame"` |
| `timeout` | Faster/slower decompiling | `timeout = 10` |
| `mode` | What to save | `mode = "optimized"` |

---

## 🚀 Full Example

```lua
local saveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

saveinstance({
    -- What to save
    mode = "optimized",              -- Save essentials
    SaveOriginalScripts = true,      -- Original code
    CopyTerrain = true,              -- Include terrain
    
    -- File management
    FilePath = "MyAwesomeGame",      -- Custom name
    AvoidFileOverwrite = true,       -- Don't overwrite
    
    -- Performance
    timeout = 15,                    -- Decompile timeout
    
    -- Safety
    SafeMode = true,                 -- Won't get kicked
    AntiIdle = true,                 -- Stay connected
    
    -- Display
    ShowStatus = true                -- Show progress
})
```

---

## ✅ Success Checklist

After saving, verify:

- [ ] No error messages in console
- [ ] File was created (check location)
- [ ] File size is > 1 MB (usually)
- [ ] You can open it in Roblox Studio
- [ ] Game structure looks correct

---

## ❌ Quick Fixes

### "Can't get value"
- Usual error, ignore it

### Script doesn't run
- Check if HttpGet is enabled
- Try local file method instead

### File is empty or small
- Check console for errors
- Try again with `__DEBUG_MODE = true`

### Game crashes when loading
- Try: `IgnoreNotArchivable = true`
- Or: `IgnoreSpecialProperties = true`

---

## 📝 What's Saved?

✅ **Saved:**
- All game objects and instances
- Original script source code
- Terrain data
- Properties and attributes
- Sound and GUI

❌ **NOT Saved:**
- Player characters (usually)
- FilteringEnabled server scripts
- Live connections and events

---

## 🎓 Next Steps

1. **Open in Studio**: Right-click saved file → "Open in Roblox Studio"
2. **Explore**: Check that everything looks right
3. **Edit**: Make changes and publish your version
4. **Learn More**: Read [README.md](README.md) for advanced options

---

## 🆘 Need Help?

**Common Issues:**
- [See Troubleshooting in README](README.md#troubleshooting)
- [Installation Guide](INSTALLATION.md)
- [Full Documentation](README.md)

**Get Support:**
- GitHub Issues: Report bugs
- Discord: Get help from community
- Documentation: Read comments in code

---

## 💡 Pro Tips

1. **Always backup first** before trying new options
2. **Use SafeMode** if worried about detection
3. **Start with defaults** then customize
4. **Check console** for any warnings
5. **Keep old saves** as backup

---

## 🎉 You're Ready!

```lua
-- Here's your one-liner:
loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))()

-- Or with options:
loadstring(game:HttpGet("https://raw.githubusercontent.com/yourusername/saveinstance-new/main/saveinstance.luau", true))(){ SaveOriginalScripts = true, CopyTerrain = true }
```

**Enjoy saving games!** 🚀

---

### Need More Details?

- **Full Guide**: See [README.md](README.md)
- **Installation**: See [INSTALLATION.md](INSTALLATION.md)
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md)
- **Updates**: See [CHANGELOG.md](CHANGELOG.md)

**Last Updated:** 2024-11-29 | **Version:** 2.0.0
