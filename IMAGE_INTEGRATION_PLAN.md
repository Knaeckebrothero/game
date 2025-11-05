# Image Integration Plan: Grid System with Hand-Drawn Assets

## Overview
This document outlines the plan for integrating hand-drawn scanned images into the grid-based game system, replacing simple pixel/character representations with actual artwork.

---

## Phase 1: Project Setup & Image Management

### 1.1 Directory Structure
Create the following directory structure for organizing assets and code:

```
game/
├── assets/
│   ├── scans/
│   │   ├── original/      # Original high-res scans
│   │   └── processed/     # Optimized game-ready images
│   └── sprites/           # Final sprite versions
├── src/
│   ├── core/              # Core game logic
│   ├── rendering/         # Display and rendering
│   └── utils/             # Utility functions (image processing)
├── tests/
└── docs/
```

### 1.2 Image Preprocessing
Create a script to process scanned images with the following capabilities:

- **Resize** to appropriate dimensions (e.g., 32x32, 64x64 pixels per grid cell)
- **Optimize** file size (compress without losing quality)
- **Convert** to PNG with transparency support
- **Create sprite sheets** if multiple assets exist
- **Background removal** (if needed for islands/player)
- **Batch processing** for multiple scans

---

## Phase 2: Grid System Architecture

### 2.1 Grid Data Structure
Define a robust grid representation:

- Grid dimensions (configurable: 10x10, 20x20, etc.)
- 2D array/matrix to represent the game world
- Each cell contains:
  - **Type**: empty, island, player, terrain, etc.
  - **Image reference/key**: links to asset registry
  - **Position**: (x, y) coordinates
  - **Properties**: traversable, collision, interactive, etc.
  - **State**: for animations or state changes

### 2.2 Image Registry System
Create an asset management system:

```python
class AssetRegistry:
    - load_all_assets()      # Load processed images at startup
    - get_image(key)         # Retrieve image by key
    - cache_management()     # Memory-efficient caching
    - image_types:
        - player_sprites
        - island_variants
        - terrain_tiles
        - effects/particles
```

---

## Phase 3: Rendering System

### 3.1 Display Options
Choose rendering approach based on project requirements:

#### Option A: Terminal-based (ASCII/Unicode)
- **Pros**: Works everywhere, no dependencies
- **Cons**: Limited visual fidelity
- **Use case**: Prototyping, retro aesthetic
- Can use colored Unicode blocks to represent images

#### Option B: Pygame (Recommended)
- **Pros**: Full image support, sprite rendering, cross-platform
- **Cons**: External dependency
- **Use case**: 2D games with pixel art
- Best for hand-drawn scanned images

#### Option C: Web-based (HTML Canvas/Pixi.js)
- **Pros**: Browser-based, easy sharing, rich visuals
- **Cons**: Requires web stack
- **Use case**: Web games, multiplayer

### 3.2 Rendering Pipeline
```
Grid Data → Image Registry → Renderer → Display
```

**Rendering Process:**
1. Loop through grid cells
2. For each cell with an object:
   - Get image reference from registry
   - Calculate screen position (grid coords → pixel coords)
   - Apply transformations (scale, rotation)
   - Draw image with proper layering
3. Handle overlays, UI elements
4. Update display

---

## Phase 4: Implementation Steps

### 4.1 Core Components to Build

#### 1. GridManager
```python
class GridManager:
    - initialize_grid(width, height)
    - get_cell(x, y)
    - set_cell(x, y, value)
    - is_valid_position(x, y)
    - get_neighbors(x, y)
```

#### 2. ImageProcessor
```python
class ImageProcessor:
    - load_scan(filepath)
    - resize_image(target_size)
    - optimize_quality()
    - remove_background()
    - save_processed(output_path)
    - batch_process(directory)
```

#### 3. AssetLoader
```python
class AssetLoader:
    - load_all_assets(directory)
    - get_asset(key)
    - preload_cache()
    - unload_unused()
```

#### 4. Renderer
```python
class Renderer:
    - initialize_display(width, height)
    - render_grid(grid_data)
    - render_sprite(image, x, y)
    - clear_screen()
    - update_display()
```

#### 5. GameLoop
```python
class GameLoop:
    - initialize()
    - handle_input()
    - update_game_state()
    - render_frame()
    - main_loop()
```

### 4.2 Player & Island Integration

#### Player System
- Load player image(s) from scans
- Track player position in grid
- Update grid when player moves
- Support animation frames:
  - Idle
  - Moving (up, down, left, right)
  - Special actions
- Handle player-island interactions

#### Island System
- Load different island variants from scans
- Place islands at specific grid coordinates
- Support different island types/sizes
- Handle collision detection
- Support multi-cell islands (islands spanning multiple grid cells)
- Interactive islands (can be visited, have properties)

---

## Phase 5: Technical Considerations

### 5.1 Performance Optimization
- **Preload all images** at startup to avoid runtime loading
- **Use sprite sheets** to reduce file I/O operations
- **Dirty rectangle rendering**: only redraw changed areas
- **Tile-based rendering** for large grids
- **Culling**: don't render off-screen elements
- **Image caching**: keep frequently used images in memory

### 5.2 Image Quality Management
- Start with lower resolution (64x64 per cell) for testing
- Maintain aspect ratio during scaling
- Use bilinear/bicubic interpolation for smooth scaling
- Keep original scans separate from game assets
- Version control for processed assets
- Document optimal scan settings:
  - DPI: 300-600 for originals
  - Format: PNG for transparency
  - Color mode: RGBA

### 5.3 File Size Management
Given concerns about high-resolution scans:
- **Compress** images appropriately (PNG optimization)
- **Target size**: ~50-200KB per sprite
- **Batch conversion**: automated pipeline
- Use tools like:
  - `Pillow` for Python-based processing
  - `pngquant` for PNG compression
  - `ImageMagick` for batch operations

---

## Recommended Implementation Order

### Step 1: Setup & Organization
- [ ] Create directory structure
- [ ] Upload scanned images to `assets/scans/original/`
- [ ] Set up version control for assets (.gitignore for large files)

### Step 2: Image Processing
- [ ] Build image preprocessing script
- [ ] Process all scans to game-ready sizes
- [ ] Create asset registry/manifest file
- [ ] Test image loading

### Step 3: Basic Grid System
- [ ] Implement GridManager class
- [ ] Create simple grid representation
- [ ] Test with placeholder data

### Step 4: Rendering Foundation
- [ ] Choose and set up rendering library (Pygame recommended)
- [ ] Implement basic renderer
- [ ] Test rendering with placeholder images

### Step 5: Asset Integration
- [ ] Implement AssetLoader
- [ ] Load processed images into renderer
- [ ] Replace placeholders with actual artwork
- [ ] Test display

### Step 6: Player & Islands
- [ ] Add player sprite and movement
- [ ] Place island sprites on grid
- [ ] Implement collision detection
- [ ] Test interactions

### Step 7: Polish & Optimization
- [ ] Performance profiling
- [ ] Optimize rendering pipeline
- [ ] Add animations/transitions
- [ ] Final testing

---

## Technology Stack Recommendation

### Core Technologies
```
- Python 3.8+
- Pygame (2D rendering)
- Pillow/PIL (image processing)
- NumPy (grid/array management)
```

### Development Tools
```
- Git (version control)
- pytest (testing)
- Black (code formatting)
- mypy (type checking)
```

### Optional Enhancements
```
- PyInstaller (creating executables)
- Tiled (map editor integration)
- pygame-menu (UI menus)
```

---

## Questions to Resolve

Before implementation, clarify:

1. **Game Type**: What kind of game is this? (adventure, strategy, puzzle?)
2. **Display Preference**: Terminal-based or graphical display?
3. **Grid Size**: How large should the game world be?
4. **Scan Details**:
   - How many scanned images are there?
   - What do they represent? (player, islands, other objects?)
   - Are there multiple frames/variations?
5. **Target Platform**: Desktop, web, or mobile?
6. **Performance Target**: Frame rate requirements?

---

## Next Actions

**Immediate priorities:**
1. Upload scanned images to repository
2. Choose rendering approach
3. Build image preprocessing script
4. Create basic grid + image display prototype

**Document created:** 2025-11-05
**Last updated:** 2025-11-05
**Status:** Planning Phase
