# Vehicle asset

The game loads the user-supplied sedan from:

`assets/sample.glb`

Babylon.js imports it at runtime and hides the procedural fallback when import succeeds. If the GLB loader or file fails, the procedural fallback remains active.
