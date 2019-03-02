To create models with PBR materials to be rendered by this project, I used [blender](https://blender.org) together with this [.bam exporter for blender](https://github.com/tobspr/Panda3D-Bam-Exporter). [YABEE](https://github.com/09th/YABEE) can also be used.

## Using Bam Exporter
Add PBR materials with the `Physically Based Shading Properties` panel that the bam exporter adds to the `Material` tab. When exporting, ensure that `Use PBS Addon` checkbox is checked.

## Using YABEE
This requires also installing the bam exporter in order to use the `Physically Based Shading Properties` panel. Follow the same instructions about adding materials using the bam exporter. When exporting, check the `Export PBS` checkbox.