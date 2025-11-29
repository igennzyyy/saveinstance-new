# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2024-11-29

### Added
- **SaveOriginalScripts** option: Automatically prioritizes original scripts from LinkedSource
- **CopyTerrain** option: Full terrain data preservation and export functionality  
- Enhanced script recovery mechanism with better LinkedSource handling
- Improved documentation and usage examples
- Package.json for better project metadata
- GitHub repository structure with proper documentation

### Changed
- Modified decompilation logic to check LinkedSource first when SaveOriginalScripts is enabled
- Updated script handling to prefer original sources over bytecode
- Improved terrain data handling in save process

### Fixed
- Better error handling for LinkedSource recovery
- Improved script cache handling
- More robust property filtering

### Improved
- Code clarity with better comments
- Enhanced error messages for debugging
- Better integration with modern Roblox versions

## [1.9.x] - Previous Versions

### Features
- Full game structure saving
- Multi-format export (.rbxlx, .rbxmx)
- Script decompilation support
- SafeMode for undetectable saving
- Anonymous mode for privacy
- Advanced filtering options
- Smart instance caching
- Property-based selection

---

## Upgrade Guide

### From v1.x to v2.0.0

The new version is backward compatible. However, new options have been added:

```lua
-- Old way (still works)
saveinstance({ mode = "optimized", timeout = 10 })

-- New recommended way
saveinstance({
    mode = "optimized",
    timeout = 10,
    SaveOriginalScripts = true,  -- NEW: Save original code
    CopyTerrain = true            -- NEW: Copy terrain data
})
```

---

## Known Issues

### Current
- Terrain data recovery requires manual script execution in some cases
- Very large games may take longer to process

### Resolved in v2.0.0
- ✅ Script source code preservation
- ✅ LinkedSource recovery improvements
- ✅ Terrain data handling

---

## Future Roadmap

### v2.1.0 (Planned)
- [ ] Enhanced terrain voxel serialization
- [ ] Improved LinkedSource caching
- [ ] Better binary output support

### v2.2.0 (Planned)
- [ ] Real-time save progress visualization
- [ ] Incremental backup support
- [ ] Custom export format options

### v3.0.0 (Long-term)
- [ ] WebGL terrain preview
- [ ] Advanced script analysis
- [ ] Distributed saving for large games

---

## Version History

| Version | Date | Status |
|---------|------|--------|
| 2.0.0 | 2024-11-29 | Current |
| 1.9.x | - | Legacy |
| 1.8.x and below | - | Deprecated |

---

**Last Updated:** 2024-11-29
