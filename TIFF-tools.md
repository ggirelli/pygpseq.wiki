### Perform automatic 3D nuclei segmentation

Run `tiff_auto3dseg -h` for more details on how to produce binary/labeled (compressed) masks of your nuclei staining channels

#### Automatic segmentation

1) Image is read and re-scaled if needed.
2) Both global and local (`--neighbour`) segmentations are performed and combined.
3) 2D mask is combined and applied (with a `logical_and` operation) to every slice in the Z-stack, if available (`-2`). If the 2D mask is labelled, the labels are retained through the whole process.
4) Objects touching the XY (and Z, if specified by the user with `--clear-Z`) borders are removed.
5) Holes are filled in a slice-by-slice manner.
6) Segmented objects are filtered based on their XY (actually, volume) compared to the provided radius range (`--radius`). Default radius range being: 10px to infinity. Any volume in the range of volume of sphere with the specified radii is kept.
7) Segmented objects are filtered based on their size over Z dimension (either absolute number of slices or size relative to the stack), as specified by the user (`--min-Z`).
8) Dilate-fill-erode operation is performed if specified by the user. Default: dilate/erode with radius 10.
9) Output is labelled (`--labelled`) and compressed (`--compressed`) if so requested.

### Identify out of focus (OOF) fields of view

Run `tiff_findoof -h` for more details on how to quickly identify out of focus fields of view. Also, the `tiff_plotoof` script (in R, requires `argparser` and `ggplot2`) can be used to produce an informative plot with the signal location over the Z stack.

#### Out of focus

Identifies the out-of-focus images in a folder. The script supports both a slice intensity integral (default) and gradient magnitude (`-G`) modes. Plotting can be enabled with the `-P` parameter. If `-R` is specified, `.old` is appended to the filename of out-of-focus images.

### Split a tiff in smaller images

To split a large tiff to smaller square images of size N x N pixels, run `tiff_split input_image output_folder N`. Use the `--enlarge` option to avoid pixel loss. If the input image is a 3D stack, then the output images will be of N x N x N voxels, use the `--2d` to apply the split only to the first slice of the stack. For more details, run `tiff_split -h`.

### (Un)compress a tiff

To uncompress a set of tiff, use the `tiffcu -u` command. To compress them use the `tiffcu -c` command instead. Use `tiffcu -h` for more details.

### Convert a nd2 file into single-channel tiff images

Use the `nd2_to_tiff` tool to convert images bundled into a nd2 file into separate single-channel tiff images. Use `nd2_to_tiff -h` for the documentation.