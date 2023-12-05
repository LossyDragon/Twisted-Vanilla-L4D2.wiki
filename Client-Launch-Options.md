### Low shader and pool
```php
// Intended for use with low shader and low memory pool settings
+mat_phong 1                     // Re-enables phong shading (disabled by low shader settings).
+mat_bumpmap 1                   // Re-enables normal mapping (disabled by low shader settings).
+mat_fastspecular 0              // Disables "quick and dirty" specular rendering.
+mat_specular 1                  // Enables proper specular rendering.
+cl_forcepreload 1               // Forces client-side preloading.
+sv_forcepreload 1               // Forces server-side preloading.
+cl_particle_fallback_base -1    // Base for falling back to cheaper effects under load.
+r_rainparticledensity 1.0       // Restores rain particles. ```