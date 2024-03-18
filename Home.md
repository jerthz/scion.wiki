Scion is a tiny 2D oriented game making library. This wiki will tell you everything you need to get started with scion.

The lib is built on top of three main libs, wgpu/winit (for the rendering and windowing) and hecs (for the ECS). 
Scion uses ECS under the hood to handle each behaviours and features that you can use in your game, like animation, hierarchy system or collision detection.

This lib is not an oerly optimized game making lib, it's a modest lib that exposes a little engine to make quick games. 

## Features

- Basic objects
  - Square, Rectangle, Triangle, Line-Polygon, Lines
  - Sprite
  - Tilemap (only orthogonal currently)
  - Bitmap and truetype fonts
- Basic UI
  - Images
  - Buttons
  - Text
  - Input Text
- Scene & Scene controller
- Audio 
- Material 
  - Texture
  - Color 
  - Tileset 
- Animations 
  - Transformation
  - Sprite animation
  - Blinking
  - Color
  - Text
- Collision detection 
  - Square
  - Rectangle
  - Polygon
- Tiled integration 
  - Custom tiled tileset exporter
  - Custom tiled tilemap exporter


### Basic objects

Each displayed object in a game is represented by an object type