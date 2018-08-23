**Identifies the out-of-focus images** in a folder. The script supports both a slice intensity integral (default) and gradient magnitude (`-G`) modes.

Plotting can be enabled with the `-P` parameter.

If `-R` is specified, `.old` is appended to the filename of out-of-focus images.

The script checks all images in the input folder that match the specified `--pattern`. Use `--range` to change the in-focus definition.

Run `tiff_findoof -h` for more details on how to quickly identify out of focus fields of view.

