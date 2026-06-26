# Scene Complexity Analyzer

> [!NOTE]
> The Scene Complexity Analyzer was introduced in version **2026.2.0**.

The **Scene Complexity Analyzer** colors the meshes in your scene as a heatmap, so you can see at a glance which objects are the heaviest. It is a quick way to find the best candidates for simplification, exceptions, or cleanup before you start animating.

The panel is found in the **Simplify** tab and is collapsed by default.

> [!IMPORTANT]
> The Analyzer is based on the original *Complexity View* add-on by [AUREUS_WOLF](https://open3dlab.com/project/f96d3adf-750e-4115-8dc3-f96f32bf0261/), adapted for Mustard Simplify.

## Requirements

The heatmap is drawn using the viewport **Object** color, so it only works in **Workbench (Solid)** shading.

> [!TIP]
> If you are not in Workbench shading, the panel shows a notice and a **Switch to Workbench** button. Clicking it sets the viewport to Solid shading with the color set to **Object** for you.

## Modes

Select what to visualize with the **Show** option:

| Mode | What it measures |
|---|---|
| **Polygon count** | The number of polygons of each mesh, **modifiers included** (the evaluated mesh). |
| **Texture resolution** | The total pixel count of every texture across the materials of the mesh. |
| **Modifier number** | The number of active modifiers on each object. |

> [!NOTE]
> Only **visible meshes** are taken into account. Objects hidden in the viewport (or on a hidden collection) are excluded from the calculation.

## Reading the heatmap

Colors range from **blue (lowest)** to **red (highest)**, scaled between the minimum and maximum value found in the scene. A gradient **legend** is drawn in the bottom-right corner of the viewport with *Fewer / More* labels for the active mode.

> [!NOTE]
> In **Texture resolution** and **Modifier number** modes, meshes with a value of zero (no textures / no modifiers) are colored **gray** to set them apart from the rest of the scale. In **Polygon count** mode the full gradient is always used.

## Usage

1. Make sure the viewport is in **Workbench (Solid)** shading (or use the **Switch to Workbench** button).
2. Choose a mode with the **Show** selector.
3. Click **Enable** to apply the heatmap. Click **Disable** to remove it.
4. Optionally toggle **Live update** (the animation icon next to the button) to keep the heatmap in sync with the scene.

Changing the mode while the Analyzer is active re-applies the heatmap instantly.

> [!CAUTION]
> The viewport might become **unresponsive** while the Analyzer is toggled on, especially in **Texture resolution** mode, which inspects every image in every material.

### Live update

With **Live update** enabled, the heatmap is re-evaluated automatically (about once per second) as the scene changes.

> [!WARNING]
> Live update re-evaluates **every mesh on every update** and has a real performance cost. Enable it only while you need a continuously refreshing heatmap, and disable it otherwise.

## Restoring the scene

Object viewport colors are backed up before the heatmap is applied and restored automatically when you press **Disable**. You can keep working normally once the Analyzer is turned off.

> [!TIP]
> Once you have spotted the heaviest objects, head to [Modifiers](Simplify-Modifiers), [Exceptions](Exceptions), or the [Tools](Tools) to act on them.
