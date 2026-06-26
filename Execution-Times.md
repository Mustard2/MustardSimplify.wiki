# Execution Times

<img width="276" height="189" alt="Execution Times panel" src="https://github.com/user-attachments/assets/db5567d0-b1dd-47cf-a0fc-9e8217e83866" />

In this section, an estimate of the time needed to evaluate the enabled modifiers is provided.

With **Enable Animations Update**, the execution time is updated while the animation plays. The frequency of this evaluation can be set with the **Update Frame-rate** slider.

On the right of the Name/Time buttons, there is a button that can be used to update the execution times manually. This can be useful if the animation is not playing.

> [!CAUTION]
> Use **Enable Animations Update** only when the execution time is needed, and disable it otherwise. Especially with scenes that have many objects and modifiers, it can impact viewport playback performance substantially.

> [!NOTE]
> The number of modifiers set in the Modifiers settings does **not** affect the amount of performance overhead of Enable Animations Update.
