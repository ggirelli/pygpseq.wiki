### Identify out of focus (OOF) fields of view

Run `tiff_findoof -h` for more details on how to quickly identify out of focus fields of view. Also, the `tiff_plotoof` script (in R, requires `argparser` and `ggplot2`) can be used to produce an informative plot with the signal location over the Z stack.

#### Out of focus

Identifies the out-of-focus images in a folder. The script supports both a slice intensity integral (default) and gradient magnitude (`-G`) modes. Plotting can be enabled with the `-P` parameter. If `-R` is specified, `.old` is appended to the filename of out-of-focus images.
