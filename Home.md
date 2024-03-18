Scion is a tiny 2D oriented game making library. This wiki will tell you everything you need to get started with scion.

The lib is built on top of three main libs, wgpu/winit (for the rendering and windowing) and hecs (for the ECS). 
Scion uses ECS under the hood to handle each behaviours and features that you can use in your game, like animation, hierarchy system or collision detection.

This lib is not an oerly optimized game making lib, it's a modest lib that exposes a little engine to make quick games. 

## Example 

You can find examples of scion's usage in the example directory of the repository. Although, if you want to see it in action, here is a quick pic: 

### Scion in action 

To create a scion app, create a main.

```rust
fn main() {
    Scion::app_with_config_path(&path_to_config())
        .run();
}
```

Then create a scene : 

```rust
#[derive(Default)]
pub struct MyScene;

impl Scene for MyScene {
    fn on_start(&mut self, data: &mut GameData) { 
        data.add_default_camera(); // Adds a camera, mandatory to be able to render something.
    }

    fn on_update(&mut self, data: &mut GameData) {
        // do things ... 
    }
}
```

And add the scene as the main scene of the game : 

```rust
fn main() {
    Scion::app_with_config_path(&path_to_config())
        .with_scene::<MyScene>()
        .run();
}
```

And that's it !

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