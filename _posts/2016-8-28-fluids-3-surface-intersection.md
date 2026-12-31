---
layout: post
title: Fluids 3
description: Surface Intersection
image: assets/images/fluids/fluids3gif2.gif
published: true
---

This is Part 3 in a series on fluid simulations, covering a novel approach to fluid surface intersections I may or may not have invented. See **[Part 1]({% post_url 2016-8-26-fluids-1-intro %})** for the intro to the series, or **[Part 2]({% post_url 2016-8-27-fluids-2-simulations %})** for the implementation of the fluid simulations themselves.

Apologies in advance for a kinda messily edited article. There are several sections here I think I could explain better, but I'm simply out of juice at this point.

# Fluid Surface Intersection

An expectation from a good interactive fluid in a game is some sort of "shoreline" or "sea foam" around objects that intersect the surface. Without this effect, it often looks like the intersecting object is more just clipping into the water mesh. Additionally, having runtime surface intersection data available in our fluid simulation enables us to do a *lot*. If we There are a number of techniques that can be leveraged to determine surface-intersection & create shorelines.

## Common Implementations

Let's look at [DREDGE](https://store.steampowered.com/app/1562430/DREDGE/), a cute, spooky fishing game I played recently, with some nice looking simplified water.

![A screenshot of the game DREDGE, showing a mangrove environment. The roots/trunks of trees have a white foamy ripple effect where they penetrate the water.](../../../assets/images/fluids/dredge.jpg)

You can see in the screenshot the "shoreline" effect I'm talking about. There's a white foamy border visible where the trees intersect the water. I believe this is composed of the following two effects:

- **Screen-space Depth Effect** - You'll notice the shorelines look different in some places. Look closely at the slim trees in the bottom right of the screenshot, and youll realize that the foamy effect is clipped to the silhouette of the tree. This is where only the screenspace depth blend effect is visible. When the transparent water is being drawn to the screen, it looks at the opaque scene it's being drawn on top of, and compares the depth of the water pixel to the depth of the opaque pixel behind it, and changes the water color and opacity based on that difference in depth. In fact, this effect is also responsible for the appearance of "cloudiness" in the water that makes the trees fade out as they get deeper. <br><br>This is a relatively cheap and easy-to-implement effect that reacts as objects move, but it's imperfect as a single solution. It clips at the boundary of the opaque object on the screen, which can make it look different based on viewing angle and fails to represent an effect on the water's surface surrounding the object on the sides of a penetrating object. Also, because this is a screenspace effect we can't use it in our simulation.

- **Texture-space distance field effect** - The thicker trunks have some nice curved shoreline ripples around them, which radiate outward over time in-game. This uses a *distance field*, which, put simply, is a texture where each pixel stores the distance to the nearest surface. (I'll go into more depth on distance fields later in the article.) DREDGE's developers shared a [video](https://www.youtube.com/watch?v=1HO1U-d4G4c&t=166s) where you can see this texture, a massive 2k texture representing data describing the entire map's water, including depth, shorelines, cloudiness, etc.
<br><br>Distance fields are a great way to store data to use for shoreline ripples, but in DREDGE this texture is static, either baked by some tool in the editor or manually drawn at editor-time. If an island were to move at runtime, it would not carry its shoreline ripples with it. That's fine for DREDGE, but we want maximum interactivity in our fluid simulation. 

## Orthographic Depth Capture

A common solution for dynamic shoreline ripple effects uses a separate orthographic camera that hovers above the water's surface, looks down, and captures depth. Here's a simple version of what that looks like.

![A simple representation of a godot scene with an ortho depth/intersect mask setup for water surface intersection. A red sphere "floats" in the water, and a preview of the camera shows an above-view where the water surface is visibly clipping into the object.](../../../assets/images/fluids/simple_ortho_depth_setup.PNG)

The idea here is that you'd use this separate camera, compare the scene depth to the depth of the fluid, and draw shorelines based on that. You can clearly see here in the preview where the water intersects the surface. You can even use the depth-offset texture in the fluid simulation to get an accurate representation of where the fluid surface is with this approach! 

However, this approach stops working when the sphere here floats higher, such that the area under the water is below its midpoint. The more general rule that describes this case, is that surfaces that are "overhanging" inclines will fail to be captured. This is solvable with a camera sandwich, where you have one ortho depth camera above the surface, and another below, and combine the results of the two to get your intersect mask.

![Previous view, but the red sphere intersects the water but its center is above the waters surface. A new ortho depth camera sits below the waters surface and looks up.](../../../assets/images/fluids/sandwich_ortho_depth_setup.PNG)

You can see here that despite the ball being above the surface and intersecting it, the camera below can see the intersection. An improvement, even if it costs us another render pass. There are a couple much stickier problems though.

![Previous view, but with a yellow capsule and an orange torus in the water instead.](../../../assets/images/fluids/ortho_depth_problems.PNG)

1) **Vertical Walls.** The yellow capsule in the above image has vertical walls, which the ortho depth capture cannot see because they're parallel with its view direction. We can't tell where the capsule intersects the water this way. This is an edge case, but a lot of games have vertical objects for walls, dock posts, etc.

2) **An intersecting surface underneath a non-intersecting surface.** The orange torus is submerged such that its intersection mask should be two roughly-circular blobs, but the inner hole of the torus is completely invisible to the depth capture from this angle, both from above and below. This is also a very common circumstance that can result in discontinuities along your outline.

## Fancy New Solution - Some Sort Of Additive Backface/Frontface Mask? Help I dont know what to call it

I believe I've come up with a mostly-foolproof, if somewhat expensive, solution for determining surface intersections that avoids all of the above issues. I'm not sure what to call it. I haven't seen this approach described anywhere, though I super duper doubt that I just invented it wholecloth.

The high-level summary: we will use an orthographic camera in a similar manner to the previous depth-based approach, but...
- the orthographic camera will not be sampling depth, just scene color.
- each object that should be able to intersect the surface of the fluid will be rendered using a specific surface shader for this fluid intersection pass. This can be done one of at least two ways.
  1. A **"twin" duplicate mesh rendered exclusively in a separate render layer,** configured identically to the object but with this fluid-intersection surface shader. I followed this approach - it technically adds more nodes to the scene hierarchy (possible perf hit as objects increase) and you would need to do a bit of extra work to twin skeletal meshes' poses, but realistically not a huge deal. Also lets you use a different mesh for the view than the fluid-intersect, in case the constraints this approach imposes might be restrictive of your art style.
  2. **Use RenderingServer to render your objects using the ortho camera in a completely separate scenario.** I came across this as a possibility but you have to do a lot of fairly involved low-level setup in code and it looks like a pain. That said, it seems like it would be more performant on the CPU and memory side (cut out the node hierarchy entirely) if youre willing to work with that.

Here is a rough diagram illustrating how objects will be rendered for the surface-intersection pass.

![A diagram illustrating the concept.](../../../assets/images/fluids/diagram.png)

First, each object runs its surface shader. This surface shader does two things:
1. **Mask out any pixels that lay above the fluid surface.** This is illustrated by the "grey ghost" silhouettes above. Each object's shader keeps a reference to the heightmap texture of the fluid, as well as the transform data of the fluid surface (location, rotation, size). It takes the worldspace position of the rendered pixel and remaps that from worldspace to UV space on the fluid. It compares the heightmap value at that UV coordinate to the height of the current pixel, and if the current pixel is above it, we `discard` the pixel.
2. **Render** **+1**{: style="color: #69d372;"} **if front-facing, and** **-1**{: style="color: #ff5555;"} **if back-facing.** In the above image, a red outline indicates that that surface is a back-face from the perspective of the camera, and a green outline indicates the surface is a front-face. Because this uses additive blending, all front & back faces under a given pixel will render on top of one another, not just the one nearest to the camera. To implement this, GLSL exposes `FRONT_FACING`, a boolean value that's true if the currently rendered pixel's surface normal is a front-face, and false if it's a back face. We also need to disable backface culling to support this using `render_mode cull_disabled`. 

Finally, we look at the resulting rendered image, which now contains the sum of front-face +1s and back-face -1s in each pixel. If the resulting value is negative, we know that this pixel lies inside an object that intersects the surface.

<video src="../../../assets/images/fluids/fluid_surface_intersection.mp4" muted controls width="100%"></video>
This results in our fluid-intersection mask! You can see this represented on both the surface of the water (red = intersecting) and in the quad in the background (black = intersecting). You'll notice that waves are respected, it works for toruses and vertical walls, and as the player capsule passes through objects they union properly.

I said this solution is mostly foolproof, because this assumes that all meshes being rendered are **manifold** meshes, meaning they're fully enclosed/watertight meshes with no holes or loose triangles that are not part of an enclosed surface. "Hole" in this context doesn't refer to something like a donut hole - that's perfectly well supported with this method. Quads, hair, fabric or other meshes with no volume may not work with this approach.

**Why does this work?** The foundational rule that this relies on is that if you start outside of a manifold 3D object, add one when you pass into it, and subtract one when you pass out of it, you can tell if you're inside or outside of it by whether your resulting sum is 1 or 0. Entering and then exiting the object cancel each other out. By rendering a scene with all our meshes doing this additive blending based on face direction, we essentially draw a path from the camera's far clip plane to the near clip plane, following the +1/-1 rule by checking front & back faces. But because we discard parts of the mesh that are above the surface, we're essentially treating the water's surface like the near clip plane of the camera, and thus the end point of our path, and can determine whether that position is inside or outside the mesh using that rule. (maybe draw this? idk)

There is some mathematical grounding for this (namely, the Jordan-Brouwer Separation Theorem) but it's terribly dense and my eyes glazed over after about 2 seconds.

**Why do we need this to be additive? Why not opaque?** You could use the opaque render-mode in your fluid-intersection meshes, and just check for the backface -1 output value directly, but you would take on another constraint: no intersecting meshes. Using the additive blend mode approach here, two objects with overlapping meshes union their mask areas because additive blending is order-independent transparency. With an opaque blend mode though, you get the following possibility. Here we have two spheres that overlap one another, one on top of the other. The lower sphere is completely submerged, and the higher sphere is floating, about halfway submerged.
<div class="box alt">
	<div class="row 50% uniform">
		<div class="6u"><span class="image fit"><img src="{% link assets/images/fluids/diagram_opaque_bad.png %}" alt="" /><p>This illustrates the issue you'd run into using the opaque blend mode. Because opaque only renders the surface nearest to the camera, the top, front-facing region of the lower sphere will override the bottom, back-facing region of the higher sphere, causing the result to label the region as non-intersecting.</p></span></div>    
		<div class="6u"><span class="image fit"><img src="{% link assets/images/fluids/diagram_additive_good.png %}" alt="" /><p>Here you can see how the additive approach handles this case gracefully. Because additive blending is order-independent transparency, the specific positions of surfaces being rendered doesnt matter. If you imagine the line being traced dragging left and right, the order of those +1s and -1s might change where the spheres intersect, but they'll all still sum to a negative value.</p></span></div>
  </div>
</div>

## Generating Distance Fields
So, now we've got a fluid intersection mask. Great! But this only tells us what pixels are inside and what are outside. Our texture doesn't know which pixels are "close to" a surface or how close they are. For this, we want to generate a **distance field**. A distance field is simply a texture where every pixel stores the distance to the nearest surface. 


<div class="box alt">
	<div class="row 50% uniform">
		<div class="6u"><p>This is an example of what a <b>signed distance field</b> for a circle would look like, with each pixels value read out as a number. This example is "signed" distance field because it shows negative values for pixels inside of an object, and positive values for pixels outside the object. 
    <br><br>
    An unsigned distance field would instead show only the positive values, and pixels inside the object would all read as 0-distance pixels. This requires slightly less computation to generate, so we'll be making one of these.
</p></div>    
		<div class="6u"><span class="image fit"><img src="{% link assets/images/fluids/sdf_example.png %}" alt="" /><p>Image is courtesy of Chris Cummings' <a href="https://shaderfun.com/2018/03/23/signed-distance-fields-part-1-unsigned-distance-fields/">SDF article series on Shader Fun</a>, which is a good read if you'd like to know more about distance fields!</p></span></div>
  </div>
</div>

Distance fields are useful for a number of things, including smoothing out sophisticated, hard-edged shapes for fonts, rendering outlines, and composing simple shapes into more complex ones. For this, it gives us a nice ramp that radiates outward from the edges of objects intersecting our water, which enables us to do a number of things.
- **Shoreline Ripples** : Using the same technique that DREDGE's water uses, but we'll be able to generate it frame-by-frame. 
- **Velocity Induction** : By comparing last frame and this frame's distance field, we can actually pretty accurately infer the velocity of a nearby object in the fluid surrounding said object. Pixels in the direction of an objects motion will see their distance change proportionally to the object's velocity, with pixels in front seeing a decrease in their distance and pixels behind seeing an increase. We can use this in both our wave and advection simulations.
  - In the wave sim, we can model displacement as an object moves around. We can induce wave crests in front of moving objects (-Δd) and troughs behind moving objects (+Δd).
  - In the advection sim, we can model the induced velocity in the fluid surrounding a moving object. Simply looking at the difference between last frame's and this frame's pixel isn't enough though. That tells us some scalar info about the velocity (how fast, and is it moving toward/away from this pixel), but the pixel doesnt know which direction that velocity is - the moving object could be moving toward the pixel from any direction. What we can do, though, is look at the local slope of the distance field. By sampling the adjacent pixels (up, down, left, right), and looking "down the slope" toward zero, we know that direction is where the nearest surface is, and can use that as the direction component of our velocity.
  A problem with this approach, unfortunately, is when objects enter or exit the simulation texture, you get a "pop-in" effect, where pixels that were pretty far from an object one frame are suddenly right next to an object the next, and infer an enormous velocity as a result. This happens for objects that "walk" in from the side or "jump" into it from above or below. I have not solved this yet! Aaaa

# Very Smooth Outro

...I've petered out of energy I'm willing to spend on these articles I'm assuming nobody's gonna really read, and I miss actually working on my game project, so skipping ahead here.

- I generate these distance fields from the mask texture using the Jump Flood Algorithm, for which there are a bunch of good explainers. [Here's one I just found with some nice interactive visuals.](https://matigekunstintelligentie.com/jump-flood-algorithm/). Special blit shader that I call iteratively within a frame that runs the JFA on the mask texture that then outputs a DF at the end. Likely youll want to have 1) a special blit material to convert the mask to a JFA compatible format at the start, and 2) a special blit shader to convert from the final JFA step to distance field at the end. I pass the resulting distance field into the wave sim and advection sim to create waves + advection currents. Also pass it to the rendered fluid surface shader to get some shoreline visuals. I store last + current frames distance fields separately so we can compare them to infer motion in intersecting objects over time.
- I don't have a good solution for resolving how simulation pixels should behave while inside an object, or when transitioning into or out of the inside of an object. Current approach does not handle this terribly well, values get stomped and freshly-entering objects blow up the distance field in their region the frame they appear which results in some crazy wave jumps. If I continue working on this in the future that'd be my next line of inquiry. 

Here's a shotgun of some videos showcasing this kinda lategame stuff that I failed to get around to explaining in depth.

<video src="../../../assets/images/fluids/distance_field_ripples.mp4" muted controls width="100%"></video>
This video demonstrates roughly how you'd implement something like the shore wave ripple effect in DREDGE and similar games. Obviously this looks way too regular, you'd want to throw some scrolling noise or something like that to perturb that wave and blend it out in some areas, but otherwise this is pretty simple. Just `sin(x + time)` with some math to suit your desired frequency and emission rate. Also multiplied by the distance field value, remapped such that we blend out the ripples at greater distances. I recommend using desmos web graphing calculator to noodle with numbers and formulas.

<video src="../../../assets/images/fluids/wave_intersect_collision.mp4" muted controls width="100%"></video>
This video demonstrates my imperfect solution to waves reflecting off of arbitrary obstacles. Energy is not conserved here, you'll note the bounced wave is much smaller. The implementation is pretty simple - if a sampled neighbor pixel is inside a volume, we use the current pixel's value as that neighbor pixel's value. With a signed distance field you could probably solve this in a much more elegant way, since you could extrude internal pixels out to find the nearest edge.

<video src="../../../assets/images/fluids/temporal_distance_field.mp4" muted controls width="100%"></video>
This video demonstrates a possible solution to the "pop-in" issue that my distance field approach has - just slap a temporal blend on it and call it a day. (This specific video actually doesnt blend on pop-in, only pop-out, but you get the idea.) This is what we in the biz call Doing An Unreal Engine. I didnt get far with testing this, but genuinely, I could see a temporal solution to smoothing out discontinuities working pretty okay.

<video src="../../../assets/images/fluids/df_induced_velocity.mp4" muted controls width="100%"></video>
This video shows the result of some shader math I did to extract the "velocity" of objects using last-frame & current-frame distance field data. This specifically is just a delta between last frame + this frame, blended on the distance field so only pixels near an object are affected. Completely procedural. This can directly be piped into the wave sim, using the red "behind" areas to push position downward, and the green "ahead" areas to push position upward, to simulate displacement from motion. For the fluid advection sim, you can use the local gradient/slope of the distance field to determine which direction to induce motion in.

## Thanks for reading!
If you're dissatisfied by this kinda anticlimactic end, sorry! It turns out that writing a good educational article is hard. Feel free to reach out to me directly, especially if you found it helpful or you've got any questions! I'd be happy to help. I have no idea who would find this article, let alone read it all the way through and follow along all this way.