The `gpseq_fromfish` script allows to add GPSeq-like information (i.e., radial position) to FISH signals retrieved with other tools. Run `gpseq_fromfish -h` for more details.

### Prepare your data

The minimum input comprises:

- A **dot coordinates table**, with the coordinates to the center of each FISH signal. The table should have at least the following columns:
    + **File**: integer number corresponding to the image series. This is used to identify the corresponding DNA staining image (expected file name notation: `channelName_seriesNumber.tif`, e.g., `cy5_001.tif`).
    + **Channel**: channel label.
    + **x**, **y**, **z**: dot center coordinates.
- An **image directory** containing the (possibly deconvolved) DNA staining tiff images. These are used to segment nuclei and characterize the nuclei. If the images where previously segmented, a **mask directory** can be provided with the `-m` option.
- An **output directory** where the output is written to. The folder is created if it does not exists. Running the scripts on the same output folder will overwrite the data (sometimes only partially) without showing any warning, and is thus adviced against.

### Run `gpseq_fromfish`

The most basic way of running `gpseq_fromfish`, which uses the default values of all optional parameters, requires only three informations mentioned in "**prepare your data**". For example:

```bash
gpseq_fromfish /home/ggirelli/dot_coordinates_table.tsv /home/ggirelli/dna_staining_folder/ /home/ggirelli/output_folder/
```

Run `gpseq_fromfish` with no parameters for a *brief* recap of all the options. Run it with `-h` for a detailed help page.

```bash
usage: gpseq_fromfish [-h] [-a Z Y X] [-d sep] [-D npx]
                      [--dist-type {center_max,center_percentile,diffusion}]
                      [-t nthreads] [-m folder] [-M prefix] [-P axis_fraction]
                      [-C channel [channel ...]] [--inreg INREG]
                      [--nbins NBINS] [-u] [-y] [--labeled] [--compressed]
                      [--dilate-Z] [--noplot] [--no-compart-plot] [--version]
                      dotCoords imdir outdir
```

#### Important parameters

- `-a` to specify the voxel sides in Z/Y/X order (space-separated). This parameter is critical for proper isotropic distance calculations in 3D.
- `-D` to specify of how many pixels to dilate the nuclear masks.
- `-C` to specify channels that should be disregarded during the analysis.
- `--dist-type` to specify how to calculate the lamina distance. `center_percentile` (default) to define the nuclear center as the 1% voxels with the highest distance from the nuclear lamina (mask border). `center_max` regards only the top voxel(s) as center. `diffusion` simulates enzyme diffusion (assuming and homogeneously dense nucleus) with an iterative anisotropic Gaussian blurring and uses the time at which the enzyme reaches a voxel as proxy for the "distance" from lamina.
- `--dilate-Z` to dilate the nuclear masks also over Z, instead of the default which is only over XY. The dilation is isotropic, i.e., it takes into account the voxel side aspect provided with `-a` to proportionally dilate over the different dimensions.

#### If segmentation was previously run

- `-m` to provide the path to a folder with the previously generated masks. The masks are generated and saved to the provided folder if not found.
- `-M` for the prefix of the masks.
- `--labeled` whether to generate/expect binary or labeled masks.
- `--compressed` whether to generate masks in compressed tiff format. The compressed format is not comaptible with FIJI, use `tiffcu` to un/compress them if needed.

#### Additional parameters

- `-P` for nuclear compartment analysis details. It defines the "*pole*" compartment as those voxels at the extremities of the major axis. Specifically, the user should provide the fraction of semi-axis the will belong to the pole.
- `--nbins` to specify the number of bins from lamina to center for the density profile generation.

#### Advanced parameters

- `-d` to specify a different column separator for the input dot coordinates table. Defaults to tabulation.
- `-t` to parallelize over multiple threads.
- `--inreg` to change the regular expression used to identify tiff images.
- `-y` to skip the settings confirmation prompt and proceed with the analysis directly. This is especially useful when running a number of analyses from a batch script.
* `-u` to trigger debugging mode, which saves a number of intermediate results.
- `--noplot` to disble all plots.
- `--no-compart-plot` to disable plots related to the nuclear compartment analysis.

### Interpret the output

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Adipisci neque quibusdam repellat tenetur obcaecati illum, sint dolores ducimus, ratione repellendus assumenda delectus nulla earum, accusantium amet consequuntur consectetur. Porro, voluptate?

### Merge the output from multiple datasets with `gpseq_fromfish_merge`

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Illum, sapiente voluptates corporis provident, aliquid excepturi. Facere similique hic veniam at recusandae expedita ratione beatae error labore. Eos odio rerum quae.