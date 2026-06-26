# Shape Keys

![Shape keys](https://github.com/user-attachments/assets/f3edae98-2a1e-4242-a5fd-8fec39e39998)

Several options are available for Shape Keys.

There is a distinction between **Driven Shape Keys** (i.e., the value is driven by a Driver or an Animation Keyframe) and **Non-Driven Shape Keys**.

> [!IMPORTANT]
> The options for driven and non-driven shape keys are **completely independent** of each other.

## Global Settings

These are available only for **non-driven** Shape Keys.

* **Disable only when Null**: if active, only non-driven shape keys with value = 0 are muted; if disabled, all non-driven shape keys are muted.

## Driven Shape Keys

These are available for **driven** Shape Keys, and they are independent of the Global Settings.

* **Disable if with Animation Key-Frames**: animation-driven shape keys are muted when this option is active; otherwise they are left un-muted regardless of their value and the Global Settings.
* **Disable if with Drivers**: driver-driven shape keys are muted when this option is active; otherwise they are left un-muted regardless of their value and the Global Settings.
  * **Disable only when Null**: if active, driver-driven shape keys are muted only if their **current** value is null; otherwise all driver-driven shape keys are muted.
