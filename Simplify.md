# Simplify

Click on **Simplify Scene** to disable features of the scene and the objects that are usually not needed when just animating.

An additional option, relevant only for Eevee, simplifies the Normal nodes for better **Material Preview** / **Rendered** viewport performance.

> [!WARNING]
> Remember to turn the Normal nodes simplification **off** before rendering!

## Options

In the Options, you can:

* Choose to activate/deactivate **Blender Simplify** when Simplify Scene is active. Some additional options are available to control this function.
* Specify features to be simplified. For instance, if drivers are needed in the scene, uncheck **Drivers**.

Additional options are available for Modifiers and Shape Keys:

* **[Modifiers](Simplify-Modifiers)** — select which modifier types are simplified.
* **[Shape Keys](Simplify-Shape-Keys)** — control how driven and non-driven shape keys are handled.

> [!TIP]
> If some objects should never be simplified, add them to the [Exceptions](Exceptions) instead of disabling features globally.
