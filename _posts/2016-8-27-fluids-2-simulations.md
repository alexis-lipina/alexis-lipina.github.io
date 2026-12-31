---
layout: post
title: Fluids 2
description: Simulations
image: assets/images/fluids/fluids2gif.gif
published: true
---

This is Part 2 in a series on fluid simulations, covering some different simulations & building up to wave propagation and fluid advection. See **[Part 1]({% post_url 2016-8-26-fluids-1-intro %})** for background & technical setup of ping-pong buffers.

## Texture Simulations

Currently, our simulation blit shader does nothing at all with each simulation step. A good starting point is to implement some sort of texture-space motion effect, just as a proof-of-concept for an iterative simulation.

<video src="../../../assets/images/fluids/lateral_walk.mp4" autoplay muted loop controls width="100%"></video>

Arguably the simplest version of this is some sort of pixel-walk shader, where the current pixel looks at a neighbor pixel (here, the next one to the left) and simply writes that neighbor pixel's value to the current pixel's value. 

```glsl
vec4 smear_walk(vec2 uv) {
  float pixel_size = get_pixel_size(); // custom utility function to get UV width of a pixel
  return texture(previous_texture, uv + vec2(pixel_size, 0));
}
```

This results in a simple scrolling effect, a bit like a very simple river or conveyor belt. Next I wanted more authorial control over the direction of flow.

---

<video src="../../../assets/images/fluids/heightmapwalk_radial.mp4" autoplay muted loop controls width="100%"></video>

<details class="accordion">
  <summary>/// Click to expand shader code</summary>
  <div class="accordion-content" markdown="1">

```glsl
vec4 heightmap_walk(vec2 uv) {
  float pixel_size = get_pixel_size();
  vec2[] neighbor_UVs = {
    uv + vec2(0,  pixel_size), 	// up
    uv + vec2(0, -pixel_size),	// down
    uv + vec2(-pixel_size, 0), 	// left
    uv + vec2( pixel_size, 0)	// right
    };
  float current_height = texture(height_gradient, uv).r;
  float[] neighbor_heights = {
    texture(height_gradient, neighbor_UVs[0]).r,
    texture(height_gradient, neighbor_UVs[1]).r,
    texture(height_gradient, neighbor_UVs[2]).r,
    texture(height_gradient, neighbor_UVs[3]).r
  };
  float max_height = max(current_height, 
    max(neighbor_heights[0], 
    max(neighbor_heights[1], 
    max(neighbor_heights[2], 
        neighbor_heights[3]))));
  float new_value = texture(previous_texture, uv).r;
  float num_contributors = 1.0;
  // take the average of current pixel's value and the values of the highest neighbors
  for (int i = 0; i < 4; i++)
  {
    if (neighbor_heights[i] == max_height)
    {
      num_contributors++;
      new_value += texture(previous_texture, neighbor_UVs[i]).r;
    }
  }
  new_value /= num_contributors;
  return vec4(new_value);
}
```
  </div>
</details>

<div class="row">
  <p><span class="image right"><img src="{% link assets/images/fluids/radial_heightmap_gradient.png %}" alt="" /></span>This one has values slide down a "heightmap" texture, which is a separate texture from the simulation texture. The texture to the right is the heightmap used in the above animation - lighter values are "higher" than lower values. Each simulation pixel uses its UV-position to read its "height" on the heightmap, and compares that with the heights of its neighboring pixels. It then takes any pixels that share the highest local elevation (in case more than one share the spot for "highest") and averages their simulation texture color out with the current color of the pixel.
  <br><br>There are a lot of other ways this "sliding down slope" could be done differently, and arguably more elegantly - this one's pretty clumsy. We could sample diagonals to reduce some of the funky looking aliasing you can see above. We could use more sophisticated math on neighboring heights to determine the slope and properly read "up-slope" on the simulation texture as well. Lots of ways to approach this that result in subtly different behavior.
  <br><br>(Do we bring up the concept of a "kernel" here? currently this is defined later, but somewhat pertinent here)</p>
</div>
---
<video src="../../../assets/images/fluids/heightmapwalk_noise.mp4" autoplay muted loop controls width="100%"></video>
This runs the same slope-sliding shader, but uses a perlin noise texture as the heightmap instead. Isn't it neat how it "clears away" area in chunks like that? I did not expect that to happen and it probably indicates my shader isn't working as I expected in this case. That's the thing I love and hate about working with emergent simulations like this though - its very hard to predict how a change to a rule will change emergent behavior. Figuring out why something is wrong is quite difficult, but in doing things wrong you find all sorts of fun surprises that might be useful for other purposes.

<video src="../../../assets/images/fluids/gaussian_blur.mp4" autoplay muted loop controls width="100%"></video>
I also implemented a very simple neighbor-blur to roughly simulate diffusion over time, somewhat similar to how a gas might diffuse.

```glsl
vec4 neighbor_blur(vec2 uv) {
  float pixel_size = get_pixel_size();
  return (
    texture(previous_texture, uv + vec2( pixel_size, 0)) +
    texture(previous_texture, uv + vec2(-pixel_size, 0)) + 
    texture(previous_texture, uv + vec2(0,  pixel_size)) + 
    texture(previous_texture, uv + vec2(0, -pixel_size))
    ) / 4.0;
}
```

<div class="row">
  <p><span class="image right"><img src="https://upload.wikimedia.org/wikipedia/commons/1/19/2D_Convolution_Animation.gif" title="image courtesy of Wikipedia's article on kernels" alt="An animation illustrating how a convolutional kernel is applied." /></span>
  For a lot of these effects you'll notice we've been sampling adjacent pixels and performing some math on those pixels to create the new value in our current pixel. In the above example, we sample the pixels above, below and to the sides of the current pixel, in a plus shape. This pattern of a shape we "slide along" a texture pixel-by-pixel is called a <b>kernel</b>, technically a convolutional kernel.
  <br><br>A <b>kernel</b> is essentially a grid of pixels centered on the current pixel, typically 3x3, 5x5, etc. with weights assigned to each pixel to produce some biasing effect. Examples are the <b>gaussian kernel</b>, which can be used to blur an image, or the <b>laplacian kernel</b> which can be used to sharpen an image. The gif to the right shows a variation of the laplacian/sharpening kernel from <a href="https://en.wikipedia.org/wiki/Kernel_(image_processing)#Details">Wikipedia's article on kernels</a>. I strongly recommend <a href="https://setosa.io/ev/image-kernels/">this project by Setosa</a> for a more interactive explainer for kernels.
  <!--
  <br><br>(should this go into greater detail? kernels are cool and a fundamental concept here, but itd be a bit of a tangent and some work to describe well. Could see showing kernels and results for box blur, gaussian blur, laplacian sharpening, etc)
  <br><br>(We may want to show an example of how this'd look with a 5x5 gaussian kernel)
  <br><br>Fun fact - this "convolution" process, where each pixel looks at nearby pixels using some weighting algorithm, is the same sort of process that drives convolutional neural networks. 
  -->
  </p>
</div>

# Wave Propagation

<!--Our fluid is looking a bit flat right now though, and a good fluid should have some surface motion going on when you move around in it. Sadly, the sim we've got right now is good for handling *mixing* fluids like you would making a latte, but doesn't really simulate the motion of surface waves on a fluid. Below takes the fluid sim texture and offsets the vertex of the mesh downward based on mass quantity.-->
Surface waves are expected of any good interactive fluid in a game - wakes behind moving objects, ripples from raindrops, etc. Thankfully, this effect is actually not terribly difficult to implement as a simulation.

<!--
<video src="../../../assets/images/fluids/shadertoy_fluid_heightfield.mp4" autoplay muted loop controls width="100%"></video>

(It does look cool though)
<br><br>


Wave propagation is a great example of simple cellular automata that creates patterns surprisingly similar to those seen in real life. ~~(explain how we're treating the surface of the fluid as a flat sheet rather than moving stuff around, and how waves are generally excitations of some static field anyway...?)~~ In this case we aren't moving a substance around like in the "mixing" simulation. We're going to be modeling the fluid surface essentially as if it's a flat sheet, and the only motion allowed by points in that sheet is up and down.
-->

In this simulation, our texture will represent perturbations in the surface of the fluid. The surface will act like a flat sheet of fabric, and each pixel will describe a given square region of that sheet, which we'll call a "cell". Each cell will store a  **position**{: style="color: #ff5555;"} (up and down) and **velocity**{: style="color: #69d372;"} (again, up and down). We only care about vertical position and velocity because our cells will not be moving laterally, just up and down. Since Position and Velocity are only being measured in one direction, they can be single float values, only taking up our **red**{: style="color: #ff5555;"} and **green**{: style="color: #69d372;"} texture channels.
 
 The simulation follows a few rules:
 - **Cells are pulled toward the average position of their adjacent cells.** Every simulation step, a cell's velocity is modified by the position of its adjacent cells relative to its position. If adjacent cells are generally above the current cell's position, we want to accelerate up to meet them. Using acceleration and velocity rather than setting position directly is important because we want the oscillating, spring-like behavior in order to produce wave ripples. We want a cell to "overshoot" its target average a bit so that it rebounds, making a bouncy looking wavey surface. 
    - We'll be using an inverse-distance kernel here. We want to weight influence by distance to increase the effect of closer pixels relative to more distant pixels. Otherwise, waves might travel faster diagonally. The kernel below allows us to sample corner pixels, but decrease their weight so that the wave effect approximates a circle despite the simulation being made out of square cells. (0.707 here is √2 / 2, the inverse of the distance from the center pixel to the corner pixel.)
      ```
      0.707  1.000  0.707
      1.000    +    1.000
      0.707  1.000  0.707
      ```

 - **Cell velocity changes cell position.** Easy - `position += velocity`. You might notice we dont use some form of timestep/deltatime here. In my experience, having varying timesteps in this sim makes for very inconsistent behavior. Feel free to try to add a timestep if you want framerate-independence, but note that you'll need to factor that into both 1) the springy vertical motion, and 2) the wave speed, set by `step_size` in the shader below.

 - **Damp position over time.** Also easy - `position *= 0.98`. This simulates loss of energy to friction and generally improves the stability of the simulation. We do this by multiplying position by a value just shy of 1.0 every frame, to bring the position slowly back to 0 over time. Values closer to 1 will feature waves that propagate for a longer time, while lower values will make waves dissipate quickly.

 - **Wave speed is constant.**  Speed is effectively controlled by `step_size`, the distance we sample neighboring pixels. Because of this, all waves will travel at the same speed. In real fluids, waves travel at different speeds based on the depth of the fluid and the wavelength of the wave, apparently. That is not modeled here, but that's fine by me - we're going for something that *feels* like a fluid while not being strictly realistic.

 ...and thats it! Below you can see the simulation in action.

<video src="../../../assets/images/fluids/waves_position.mp4" autoplay muted loop controls width="100%"></video>

<details class="accordion">
  <summary>/// Click to expand shader code</summary>
  <div class="accordion-content" markdown="1">

```glsl
shader_type texture_blit;
render_mode blend_disabled;

uniform sampler2D previous_texture : hint_blit_source0, filter_linear, repeat_disable;
uniform float motion_induced_wave_scalar = 1.0;

// Loosely based on a shadertoy at https://www.shadertoy.com/view/3lyczW
const float acceleration_scalar = 0.3;
const float velocity_max = 0.1;
const float position_damping = .99;
const float velocity_damping = .99;

const int kernel_size = 9;
const vec2 kernel_offsets[] = {
  vec2(-1, 1), vec2( 0, 1), vec2( 1, 1),
  vec2(-1, 0), vec2( 0, 0), vec2( 1, 0),
  vec2(-1,-1), vec2( 0,-1), vec2( 1,-1)
};
const float kernel_weights[] = {
  0.707,  1.000,  0.707,
  1.000, -6.828,  1.000,
  0.707,  1.000,  0.707
};

const float step_size = 2.5;

const bool uses_distance_field = false;

float get_pixel_size() {
  return 1.0 / float(textureSize(previous_texture, 0).r);
}

vec2 mirror_uv(vec2 uv) {
  vec2 m = mod(uv, 2.0);
  return mix(m, 2.0 - m, step(1.0, m));
}

vec4 wave_sim(vec2 uv) { // xyzw = (position, velocity, [ ], [ ])
  vec4 state = texture(previous_texture, uv);
  float position = state.x;
  float velocity = state.y;
  float acceleration = acceleration_scalar * acceleration_scalar; 
  
  // acceleration induced by the neighbours
  for(int i = 0; i < kernel_size; ++i) {
    vec2 neighbor_uv = mirror_uv(uv + step_size * kernel_offsets[i] * get_pixel_size());		
    float neighbor_position = texture(previous_texture, neighbor_uv).x;
    velocity += acceleration * kernel_weights[i] * neighbor_position;
  }
	
  // induced waves from moving objects, using the intersection unsigned distance field
  velocity = clamp(velocity, -velocity_max, velocity_max);    
  
  // apply velocity to the position
  position = clamp(position + velocity, -1., 1.);
    
	position *= position_damping;
	velocity *= velocity_damping;
    
  return vec4(position, velocity, 0, 0);
}

void blit() {
  COLOR0 = wave_sim(UV);
}
```
  </div>
</details>

You'll notice that waves "reflect" off of the walls of our simulation boundary. This is because we just mirror the UV coordinates of neighbor samples if they attempt to sample outside the edge of the texture. This causes pixels near the boundary to see a "ghost mirror" wave for any wave that moves towards and intersects a wall. Many shader languages support mirror-repeat texture sampling, but godot only has repeat-enable and repeat-disable, so I implemented a quick `mirror_uv` utility function you can see used above. (visual for why this works? may not be intuitive)

Something that wasn't intuitive for me is that waves do not destroy each other when they collide - they interfere when superimposed, but pass through each other unimpeded. I figured, why would a cell that's been hit with two different waves "know" about both and preserve them? Realizing that the velocity is positive in front of the wave crest and negative behind the wave crest, and therefore the wave's data is spread out over more space & biased in the direction of its motion helped me understand. I found it helpful to draw the velocity to illustrate exactly why that happens. In the video below, red indicates an upward velocity, and green indicates a downward velocity. Pay close attention to the edge of the simulation plane as the two wavefronts' crests approach and pass through each other. 

<video src="../../../assets/images/fluids/waves_velocity.mp4" autoplay muted loop controls width="100%"></video>

(this may still fail to make the reason energy waves pass through each other intuitive. A better / step by step visualization may be necessary)

# Fluid Advection

Waves are cool, but one of my bigger goals with this project was to simulate of the mixture of two fluids. I wanted to be able to "deposit" some fluid into another, like milk poured into coffee, or mud dissipating off someone into water. I imagined that at each pixel we would store 1) some quantity of the mixed-in fluid, and 2) the velocity of the fluid. Ideally, the simulation would result in cool emergent vortex patterns and natural-looking flow. A friend of mine pointed me at Sebastian Lague, a YouTuber who's videos are both very entertaining and informative explorations of simulations. His smoke video is precisely what I was hoping to accomplish with my texture-based fluid sim.

<div style="position:relative;padding-top:56.25%;">
    <iframe src="https://www.youtube.com/embed/Q78wvrQ9xsU" frameborder="0" allowfullscreen
      style="position:absolute;top:0;left:0;width:100%;height:100%;"></iframe>
</div>

This video was a great introduction to **fluid advection**, which just means the simulation of motion of properties around a fluid (properties meaning mass, temperature, etc). That said, I confess to have been a bit overwhelmed at the prospect of replicating his work, for a few reasons.
  1. There's a lot of shader code there, and I didn't want to just copy a huge volume of code wholecloth without understanding what it was doing. 
  2. His simulation is also extremely realistic. I was curious if there was a simpler algorithm that might not *perfectly* model real fluid behavior, but would still *feel* like it does while ideally being much more performant and, importantly, legible to me.

I eventually landed on [this article by Andy Green](https://andytech.art/playing-with-runtime-fluid-simulation), which offers a peek at several approaches for simple, performant & constrained implementations of "fluid-y" behavior that, while not strictly realistic, are still interactive & responsive to the game world. I really like [this series of his on "container water"](https://andytech.art/container-water-01) & would like to try my own hand at it sometime. I digress!
<br><br>
In his article, Andy Green references Wyatt Flanders' "Me And My Neighborhood" [shadertoy](https://www.shadertoy.com/view/WtsSz2) and [PDF explainer](https://wyattflanders.com/MeAndMyNeighborhood.pdf), which is such an elegantly minimalist implementation and explanation of fluid advection. I shamelessly made a shader based on it, with some subtle modifications to suit Godot's GLSL (i.e. enabling bilinear filtering, and GLSL's 0...1 UV coordinatess instead of integer coordinates).

<video src="../../../assets/images/fluids/shadertoy_fluid_mixing.mp4" autoplay muted loop controls width="100%"></video>

This simulation is not perfect, in some ways that are apparent here. You might notice for example that some areas become more black than the base black initial color of the texture. This is because this simulation as written allows for "negative" fluid mass, and outputting a negative color value in a lit surface shader appears to cut into diffuse lighting (A thing I didn't know you could do in godot! Could be leveraged to make some cool effects...)
<br><br> 
That said, this shader is perfect for what we're doing here. Its interactive and it moves in a way that feels fluidic, even featuring emergent vortices. It's also very easy to read (for a fluid sim) and each part does a very clear job, making it much easier to start messing with different properties to try to get different behavior to happen. Below I've put Wyatt's fluid sim as I've modified it to work in a Godot blit shader, in case anyone wants to build on it (blend_disabled and filter_linear are necessary for this to work well!)

<details class="accordion">
  <summary>/// Click to expand shader code</summary>
  <div class="accordion-content" markdown="1">

```glsl
shader_type texture_blit;
render_mode blend_disabled;

uniform sampler2D previous_texture : hint_blit_source0, filter_linear, repeat_disable;

float get_pixel_size() {
  return 1.0 / float(textureSize(previous_texture, 0).r);
}

// Fluid sim by Wyatt Flanders
// PDF explainer  : https://wyattflanders.com/MeAndMyNeighborhood.pdf
// Shadertoy      : https://www.shadertoy.com/view/WtsSz2
vec4 fluid_sim_read_field(vec2 uv)
{
  // Rule 1 : All My Energy transates with my ordered Energy (velocity)
  vec2 velocity = texture(previous_texture, uv).xy;
  vec2 position_guess = uv - velocity * get_pixel_size(); // reverse advection - note the subtraction
  return texture(previous_texture, position_guess); 
}

vec4 fluid_sim_from_shadertoy(vec2 uv)
{
  // "Energy" here is all fluid data in RGBA/XYZW where...
  //    RG/XY = velocity, 
  //    B/Z = pressure 
  //    A/W = mass (quantity of substance)
  vec4 Energy = fluid_sim_read_field(uv);
  // read adjacent pixels (positive/negative, x/y)
  vec4 pX = fluid_sim_read_field(uv + vec2(1,0) * get_pixel_size());
  vec4 pY = fluid_sim_read_field(uv + vec2(0,1) * get_pixel_size());
  vec4 nX = fluid_sim_read_field(uv - vec2(1,0) * get_pixel_size());
  vec4 nY = fluid_sim_read_field(uv - vec2(0,1) * get_pixel_size());

  // Rule 2 : this pixel's pressure is an average of the pressure of adjacent pixels
  Energy.b = (pX.b + pY.b + nX.b + nY.b)/4.0;
  
  // Rule 3 : adjacent pixels pressure exerts a force on this pixel's velocity
  vec2 Force;
  Force.x = nX.b - pX.b;
  Force.y = nY.b - pY.b;
  Energy.xy += Force/4.0;
  
  // Rule 4 : pressure is changed based on the amount of velocity into and out of this pixel
  Energy.b += (nX.x - pX.x + nY.y - pY.y)/4.;

  // Mass conservation (change mass based on velocity of adjacent pixels into/out of this pixel)
  Energy.w += (nX.x*nX.w-pX.x*pX.w+nY.y*nY.w-pY.y*pY.w)/4.;  
  
  // Boundary conditions :
  float boundary_size_px = 16.0;
  if (
    uv.x < get_pixel_size()        * boundary_size_px  || 
    uv.y < get_pixel_size()        * boundary_size_px  || 
    uv.x > 1.0 - (get_pixel_size() * boundary_size_px) ||
    uv.y > 1.0 - (get_pixel_size() * boundary_size_px) )
  {
    Energy.xy *= 0.;
  }
  return Energy;
}

void blit() {
  COLOR0 = fluid_sim_from_shadertoy(UV);
}
```
  </div>
</details>
One technique this sim uses is called **reverse advection**, a technique a lot of grid-based fluid sims use to simulate motion. Each pixel in this sim stores its velocity (rg/xy), pressure (z/b), and "mass" (a/w), or whatever quantity you want moved around in the fluid (i.e. temperature). Your first reflex when writing a fluid sim might be to take each pixel's velocity, and "push" that pixels data to another pixel based on that velocity. This would be **forward advection**.
<br><br>
Unfortunately, shaders don't work like that. A fragment/pixel shader is designed to write to ONLY the current pixel, a constraint imposed by GPU parallel processing of pixels. You can't just jump to another pixel position and write data to it in a shader. Even if you could, you would run into race conditions where other "source" pixels might want to write to that "destination" pixel. **Scatter operations** - operations that take **this pixel** and throw it to some arbitrary other pixel - are not possible to do in typical shaders. (An exception is compute shaders, but we aren't doing that right now!) 
<br><br>
Instead, we can take the velocity in our pixel, trace it backwards along the negative of our velocity to get "the pixel where this pixel used to be", and pull its values into **this pixel.** This is reverse advection, and it is a **gather operation** (operations that take arbitrary other pixels and pull them into this pixel) which is much more compatible with a typical shader.

```
// NOTE : This section is confusing! 
- May want to define Gather & Scatter operations separately from describing forward and reverse advection. 
- Definitely need a better explanation of how reverse advection actually works.
  - May deserve a visual aid
```
# What's Next?

At this point, we've got some good interactive fluidy behavior! We've got both mixing fluids and waves, which respond to player presence and motion. That said, it's currently limited to player presence and motion in a very ad-hoc way. If we want to have other objects interact with the fluid suddenly that creates extra work for us. In **[Part 3, we'll cover a general approach to determining surface intersections]({% post_url 2016-8-28-fluids-3-surface-intersection %})** with arbitrary objects, and use that surface-intersection data to make "edge foam" where objects intersect the fluid, as well as allowing the motion of objects to induce motion in the fluid itself.