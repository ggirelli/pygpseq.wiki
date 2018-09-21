### Convert a nd2 file into single-channel tiff images

Use the `nd2_to_tiff` tool to convert images bundled into a `nd2` file into separate single-channel tiff images. Use `nd2_to_tiff -h` for the documentation.

When extracting 3D stacks, the script checks that the distance between consecutive slices (i.e., delta Z) is constant, and crashes otherwise. To avoid this, it is possible to enforce a specific delta Z (in um) by using the `-Z` option.

### Convert a czi file into single-channel tiff images

Use the `czi_to_tiff` tool to convert images bundled into a `czi` file into separate single-channel tiff images. Use `czi_to_tiff -h` for the documentation.