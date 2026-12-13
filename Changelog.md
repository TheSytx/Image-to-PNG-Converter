## Changelog

### [1.0.4]
- Removed unnecessary repository assets (README preview image and docs) from the release package to significantly reduce extension size

### [1.0.3]
- Fixed downloads failing silently due to blob URL being revoked before Firefox could read it

### [1.0.2]
- Add gecko add-on ID to manifest
- Add data_collection_permissions declaration to manifest

### [1.0.1]
- Fixed memory leak: blob URLs are now properly revoked after use
- Added `img.onerror` handler to ensure cleanup on failed image loads

### [1.0.0] - Initial Release
- Right-click context menu to download any image as PNG
- Supports JPG, WebP, GIF, and other formats
- Save dialog prompts user to choose download location