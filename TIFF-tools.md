### Perform automatic 3D nuclei segmentation

Run `tiff_auto3dseg -h` for more details on how to produce binary/labeled (compressed) masks of your nuclei staining channels

#### Automatic segmentation

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Repudiandae qui nemo totam numquam molestias dolores delectus aut. Animi itaque porro consequatur, doloremque nostrum quidem corporis aut est. Quo, saepe veritatis.

### Identify out of focus (OOF) fields of view

Run `tiff_findoof -h` for more details on how to quickly identify out of focus fields of view. Also, the `tiff_plotoof` script (in R, requires `argparser` and `ggplot2`) can be used to produce an informative plot with the signal location over the Z stack.

#### Out of focus

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Molestiae, explicabo hic omnis at molestias animi nulla. Consequuntur inventore, eum illum esse placeat quis culpa pariatur vero animi sed, error soluta!

### Split a tiff in smaller images

To split a large tiff to smaller square images of size N x N pixels, run `tiff_split input_image output_folder N`. Use the `--enlarge` option to avoid pixel loss. If the input image is a 3D stack, then the output images will be of N x N x N voxels, use the `--2d` to apply the split only to the first slice of the stack. For more details, run `tiff_split -h`.

Lorem ipsum dolor sit amet, consectetur adipisicing elit. A qui, repellat necessitatibus aspernatur omnis exercitationem error commodi quo harum vitae maiores aperiam delectus voluptas fuga saepe ea quia neque, modi?

### (Un)compress a tiff

To uncompress a set of tiff, use the `tiffcu -u` command. To compress them use the `tiffcu -c` command instead. Use `tiffcu -h` for more details.

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Cum, unde minima at iste doloremque? Dolore, nam saepe quo? Cupiditate, iure! Officia dolores deserunt minima nesciunt quibusdam harum, distinctio nemo. Repellat?

### Convert a nd2 file into single-channel tiff images

Use the `nd2_to_tiff` tool to convert images bundled into a nd2 file into separate single-channel tiff images. Use `nd2_to_tiff -h` for the documentation.

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Porro ad est maxime molestias earum modi ex corrupti, quaerat aut neque ipsam tenetur sunt. Id nisi perspiciatis, cum, rerum voluptatem perferendis.