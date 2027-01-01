---
layout: post
title: Fluids 1
description: Setting up texture simulation in Godot
image: assets/images/fluids/fluids1gif.gif
published: true
---

For a long time I've been fascinated by fluid simulations as a techart problem, and frustrated with minimally-interactive fluids in so many video games. I wanted to explore the broad spectrum between "physically-accurate fluid sim that runs at 2fps and cooks your GPU" and "boring noninteractive planar water with some scrolling heightmaps on it". Here I'll document my journey to an interactive, texture-based fluid simulation.

<video src="../../../assets/images/fluids/final_look.mp4" autoplay muted loop controls width="100%"></video>


This series will be limited to 2D simulations. Initially I was hoping to explore both 2D (texture-based) and 3D (particle-based) approaches to fluid simulation, but as the month went on, it became apparent that 3D was far beyond the scope of what I could meaningfully explore in this timeframe. Besides, I learned there's a surprising amount you can pull off with just 2D textures & shaders. This series assumes some core familiarity with shader programming, though I'll try to explain concepts as we go.

This article, Part 1, primarily walks through initial setup of a double-buffered self-drawing texture simulation. **[See Part 2]({% post_url 2016-8-27-fluids-2-simulations %})** to skip ahead to some actual fluid simulation implementations.

## Basic Fluid Visuals

I figured I'd start with something easy to... *dip my toes in* (sorry). I'm intimately familiar with Unreal's VFX & material system, but Godot is a new beast, so I just followed their [first](https://docs.godotengine.org/en/stable/tutorials/shaders/your_first_shader/your_first_3d_shader.html) and [second](https://docs.godotengine.org/en/stable/tutorials/shaders/your_first_shader/your_second_3d_shader.html) 3D shader tutorials to familiarize myself with the engine. Lucky for me, these tutorials result in a simple water material, which is a great starting point for this project.

<video src="../../../assets/images/fluids/basic_noninteractive.mp4" autoplay muted loop controls width="100%"></video>

This is just a subtle modification of what their shader guide leads you to create. Here I made the shader transparent and read scenedepth to make a shoreline effect and give shallow areas a lighter blue. If you'd like to recreate this, here's a shader code snippet that gets you water depth.

<details class="accordion">
  <summary>/// Click to expand shader code</summary>
  <div class="accordion-content" markdown="1">
```glsl
shader_type spatial
render_mode blend_mix; // needs to be some transparent blend mode to have access to depth

uniform sampler2D depth_texture : hint_depth_texture, repeat_disable, filter_nearest;

...

void fragment() {
  // get depth value (0...1) of opaque pixel behind water pixel
  float depth = textureLod(depth_texture, SCREEN_UV, 0.0).r; 

  // projection matrix math to convert opaque pixel screen position + depth to world position 
  vec4 upos = INV_PROJECTION_MATRIX * vec4(SCREEN_UV * 2.0 - 1.0, depth, 1.0);
  vec3 pixel_position = upos.xyz / upos.w;

  // get linear distance from opaque pixel to water surface pixel
  float offset = length(pixel_position - VERTEX.xyz); 
  
  // etc. (use offset to blend your shallows + depths colors)
}
```
  </div>
</details>

As an aside, I found Godot's variant of GLSL is pretty flexible, and the built-in shader editor has a lot of autocomplete/intellisense niceties that writing shaders in CG/HLSL with Visual Studio for Unity did not.

This is a good example of the interactive limitations of non-simulated fluids. Moving the ball around has no effect on the water, aside from the little screenspace "shoreline" outline that follows it. More sophisticated wave behavior is impossible without a simulation. Waves here are just scrolling heightmap noise and do not come from object motion or interact when hitting a surface. Displacement, currents, splashing, and other effects that would be expected from a real fluid aren't modeled here either.

## Simulation Foundations

Our goal with a 2D texture-based fluid is to have some fluid-feeling simulation that can be interacted with and change over time. There are two primary foundational components that will build our simulation: 
1. a **texture**, functioning as a grid of cells that store some data about the state of the simulation
2. a **shader**, functioning as a simple ruleset for how each grid cell's data changes over time, typically based on neighboring grid data. 

Our texture will need to be a [DrawableTexture2D](https://docs.godotengine.org/en/stable/classes/class_drawabletexture2d.html), Godot's runtime-modifyable texture (analogous to RenderTexture in Unity, or RenderTargets in Unreal). DrawableTexture2D have a family of `blit` functions which take an input texture and draw it on top of the DrawableTexture2D. Can be thought of as "stamping" the input texture onto the DrawableTexture2D at some position, with some size. One parameter you can pass into the `blit` function is a [**texture blit shader**](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/texture_blit_shader.html) to dictate the exact way the input texture affects the drawable texture. This **texture blit shader** will be where we store our simulation logic. Every frame, we will blit a DrawableTexture2D to itself using our simulation shader.

## Double-Buffering and Self-Drawing

Generally its not a good idea to write to the same texture you're reading from in a shader. In fact, usually your graphics pipeline straight up won't let you. In Godot, you'll get an error if you tell a DrawableTexture2D to blit to itself. Even if you could, it would be a bad idea because of race conditions as a result of GPU parallelism - the GPU processes all pixels in a shader at the same time on parallel threads, and some threads will complete before others non-deterministically. If each pixel cares about the state of other pixels (i.e. its neighbors), then for some pixels you'll be reading previous-frame's data, and for others you'll be reading next-frame's data that you already wrote to in this pass. Bad idea on all fronts. (NOTE that this is not a hard limitation w/ compute shaders, and approaches like red-black checkerboard parallelism can avoid race conditions, but thats *beyond the scope of this article*.)


![A diagram illustrating how double-buffering works. A figure translates to the right with each step.](../../../assets/images/fluids/double_buffering_diagram.png)

The solution is **double-buffering**, also known as ping-pong buffering. The above diagram illustrates the core concept, where the shader takes the input texture and moves its pixels to the right in the output texture. Essentially you have two textures that play leapfrog with one another, each taking turns being the "next" and the "previous". Below is an outline of what the core of our double-buffered texture simulation loop looks like in GDScript. Ping writes to pong through the blit material, then pong writes to ping through the blit material, etc.

```gdscript
@export var simulation_blit_material : ShaderMaterial
@export var texture_size : int = 256 # textures should be square & power-of-two
var full_texture_rect : Rect2i;
var texture_ping : DrawableTexture2D
var texture_pong : DrawableTexture2D
var ping = true;

func _ready():
  var ping = true;
  texture_ping.setup(texture_size, texture_size, ...)
  texture_pong.setup(texture_size, texture_size, ...)
  full_texture_rect = Rect2i(Vector2i.ZERO, Vector2i(texture_size, texture_size));
  return

func _process(delta: float) -> void:
  var texture_next = texture_ping if ping else texture_pong
  var texture_prev = texture_pong if ping else texture_ping
  ping = !ping
  texture_next.blit_rect(full_texture_rect, waves_paint_texture_pos, Color.WHITE, simulation_blit_material)
  return
```

And below is an extremely simple blit shader that just writes pixels in `previous_texture` directly to the output DrawableTexture.

```glsl
shader_type texture_blit;
render_mode blend_disabled;

uniform sampler2D previous_texture : hint_blit_source0;

void blit() {
  COLOR0 = texture(previous_texture, UV);
}
```

We also want to be able to pass in arbitrary data from outside the simulation, like when the player wades through the water and leaves a trail in their wake. For the time being, we will do this by drawing an image to the simulation texture based on the position of our character and the position & orientation of the fluid surface. The `DrawableTexture2D.blit_rect()` function is great to this end, because you can specify the exact location and size of the image you want to draw. This requires you to do a bit of transform math to convert the position of your object in worldspace to a position in UV (texture) space. Here's the one I wrote for this project, which assumes we're drawing to Godot's PlaneMesh on a MeshInstance3D

```gdscript
extends MeshInstance3D
# ...
func get_draw_rect(radius : float) -> Rect2: #radius is in pixels
  var plane_size : Vector2 = Vector2.ONE
  if mesh is PlaneMesh:
    plane_size = mesh.size
	
  var local_pos3 : Vector3 = to_local(player.global_position)
  var local_pos = Vector2(local_pos3.x, local_pos3.z)
  # origin is center on a plane in localspace, but is top left corner in UV space.
  local_pos += plane_size / 2 
  # drawable_size is the width of the drawable texture (assuming square)
  var texture_pos : Vector2 = local_pos * drawable_size / plane_size
  # again, translating origin, but for our drawn image
  texture_pos -= Vector2.ONE * radius;
  return Rect2(texture_pos, Vector2(radius*2,radius*2))
```

Importantly, when blitting some input texture to our simulation texture, we should NOT use the simulation blit shader. Our simulation shader is strictly for advancing the entire simulation space forward a step using our ping pong textures, whereas here we are writing specific data directly to a specific sub-region of the DrawableTexture. Currently we dont have any simulation logic in our simulation blit shader, but when we do, we don't want to run that logic twice for the region being drawn to. You can simply pass no shader to the blit function, but I would recommend still having a custom blit shader for this so you can control the specific way your input texture blends with the simulation texture. The default way that blit blends textures is `mix`, which blends input and output pixels based on input pixel alpha, which may be undesireable especially if you're storing specific data in your alpha channel.

This, using a simple radial GradientTexture2D whipped up in Godot lets us paint a blurry circle around our player's position onto the "fluid" surface. 

<video style="display: block; margin: 0 auto;" src="../../../assets/images/fluids/draw_persistent.mp4" autoplay muted loop controls width="75%"></video>

It's cool that we've got a texture we can draw to over time, but it's a bit boring! **[Check out Part 2]({% post_url 2016-8-27-fluids-2-simulations %})** of this series, where we'll build up some complex fluid advection and wave propagation simulations.