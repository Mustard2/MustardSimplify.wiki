Cycles Culling uses Cycles' built-in per-object culling to skip objects that fall completely outside the camera view, so they are not evaluated when rendering.

In the images above, the grey rectangle is the camera frame. Three objects are in the scene, but only two of them are inside it:

* **Off** (first image): all three objects are rendered, including the one entirely outside the camera view.

<img width="900" height="502" alt="Cycles Culling off — all three objects are rendered, including the one outside the camera view" src="https://github.com/user-attachments/assets/c9684a16-abe4-4a60-b396-ae9de13006df" />

* **On** (second image): the object outside the camera view is culled and no longer rendered; the two framed objects are unaffected.

<img width="900" height="502" alt="Cycles Culling on — the object outside the camera view is no longer rendered" src="https://github.com/user-attachments/assets/02de5956-3a53-4d22-87d3-95e2a7a4e09a" />

> [!WARNING]
> Depending on the settings, this feature might disable some important parts of the render, e.g. shadows caster by far away or off-camera Objects, or reflections. Before using this feature in production, perform some test renderings.

## How it works

When active, Mustard Simplify enables Cycles' **Camera Culling** option (normally set per-object, in Object Properties > Cycles Settings > Culling) on every object in the scene (except the ones flagged in Exceptions), instead of you having to turn it on manually one object at a time.

> [!NOTE]
> Cycles Culling only affects the Cycles render engine. It has no effect on Eevee.

> [!TIP]
> This is most useful in large scenes with a lot of set dressing or background objects outside the camera framing — culling them keeps Cycles from evaluating geometry that will never appear in the render.
