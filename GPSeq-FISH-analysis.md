* [Prepare your data](#prepare-your-data)
* [Run `gpseq_fromfish`](#run-gpseq_anim)
    - [Important parameters](#important-parameters)
    - [If segmentation was previously run](#if-segmentation-was-previously-run)
    - [Additional parameters](#additional-parameters)
    - [Advanced parameters](#advanced-parameters)
* [Interpret the output](#interpret-the-output)
* [Merge the output from multiple datasets with `gpseq_fromfish_merge`](#merge-the-output-from-multiple-datasets-with-gpseq_fromfish_merge)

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
                      [--dots-assignment-only] [--dilate-Z] [--noplot]
                      [--no-compart-plot] [--version]
                      dotCoords imdir outdir
```

```
Calculate radial position of FISH signals (dots) in nuclei.

Images are expected to follow DOTTER filename notation: "channel_series.tif".
Identified images are first re-scaled (if deconvolved with Huygens software),
then a global (Otsu) and local (median) thresholds are combined to binarize the
image in 3D. Then, holes are filled in 3D and a closing operation is performed
to remove small objects. Objects are filtered based on volume and Z size, and
those touching the XY contour of the image are discarded. If the --labeled
option is used, the generated images have identified objects labeled with
different intensity values. Both compressed and normal TIFF files are
compatible as input/output. To produce compressed TIFF files as output use the
--compressed option.

If you previously segmented your images (i.e., produced masks), provide the path
to the folder containing the masks using -m, and the prefix for the mask name
with -m. For example, with '-m /ex/mask_dir/ -M mask_', in the case of the image
file '1.tif', the script will look for the mask at "/ex/mask_dir/mask_1.tif".
If the mask can be found, it will be used, otherwise it will be generated and
then saved. This can be used also to export masks as tifs to the folder
specified with -m.

The G1 selection is actually a selection of the most represented cell sub-
-population based on flatten area and integral of DNA stain intensity. In other
words, it will selected the most represented cell cycle phase in your cell
population (generally, G1). Basically, the major peak is identified and its FWHM
is used as a range for the filter on both nuclear features.

Then, each dot is assigned to the poles (2), bottom center (1) or top center (0)
compartments. The pole compartments are defined as the 25%% of the whole volume,
by cutting perpendicularly to the major axis. Such definition can be changed
with the -P (--pole) option specifying a different axis fraction. Information on
goodnes of fit is reported and a plot is provided with each nucleus rotated and
centered.

Also, each dot is assigned an `Allele` label: -1 to dots from cells with more
than 2 dots in that channel, 0 to dots from cells with less than 2 dots in that
channel, and in the case of cells with exactly 2 dots in that channel the most
peripheral dot is labeled with 1, and the most central with 2. This is useful
when expecting 2 dots per cell-channel, i.e., in the case of one probe per
channel in a diploid cell line.

Plotting can be turned off generally with the --noplot flag, and specifically
with the --no-compartment-plot flag.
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
- `--dots-assignment-only` to use the dilated mask only to assign dots to cells, and the non-dilated (original) mask for lamina distance calculations.

#### Advanced parameters

- `-d` to specify a different column separator for the input dot coordinates table. Defaults to tabulation.
- `-t` to parallelize over multiple threads.
- `--inreg` to change the regular expression used to identify tiff images.
- `-y` to skip the settings confirmation prompt and proceed with the analysis directly. This is especially useful when running a number of analyses from a batch script.
* `-u` to trigger debugging mode, which saves a number of intermediate results.
- `--noplot` to disble all plots.
- `--no-compart-plot` to disable plots related to the nuclear compartment analysis.

### Interpret the output

Here is a list of the file automatically generated by `gpseq_fromfish`:

- `agg_vis`: folder containing the aggregated visualization plots as png files. An aggregated visualization, collapsing all nuclei in a field of view is generated both per channel and pulling the channels together, both showing the whole nucleus, and the nucleus folded along the two major axes.
- `compartments`: folder containing each nucleus (black on white) and corresponding FISH dots (each channel in a different color), where the nuclei are aligned in X and Y (not Z).
- `masks`: folder containing, for each field of view, the un-labeled mask, the dilated un-labeled mask and the labeled un-dilated mask.
- `settings.txt`: a txt file with the settings used for the current analysis. It packs a number of information useful for debugging or when opening a ticket.
- `fov_analysis.log`: the log of the analysis (also buffered to `stdin` during execution).
- `nuclei.out.*.tsv`: tabulation-separated table with information on the nuclei, one nucleus per row.
- `nuclei.pickle`: pickled Python object, specifically a list of `pygpseq.anim.nucleus.Nucleus` classes.
- `feature_ranges.txt`: range of features used to identify G1-predicted  nuclei.
- `nuclear_compartment.volume.tsv`: tabulation-separated table with information on nuclear compartments, one nucleus per row. Contains data on the nuclear compartments volume, number of dots and semi-axis length.
- `density_profile.tsv` and `volume_profile.tsv`: tabulation-separated tables with one nucleus per row, containing information on the distribution of DNA stain intensity (i.e., density) and volume (i.e., number of voxels) in a number of bins from the lamina to the center. The number of bins can be changed with the `--nbins` parameter.
- Final comma-separated output tables.
  + `wCentr.out.noAllele.*.csv`: without allele labeling and polarity.
  + `wCentr.out.*.csv`: with allele labeling and polarity.
  + The `compartment` field is coded as follows:
    * `0` for center-top.
    * `1` for center-bottom.
    * `2` for pole.

### Merge the output from multiple datasets with `gpseq_fromfish_merge`

To merge the output of multiple datasets into a set of single merged tables (usually convenient to explore the data and generate plots), we designed the `gpseq_fromfish_merge` tool.

Run `gpseq_fromfish_merge` with no parameters for a *brief* recap of all the options. Run it with `-h` for a detailed help page.

```bash
usage: gpseq_fromfish_merge [-h] -m metadata -i indir [indir ...] [-o outdir]
                            [-a Z Y X] [-d sep] [-t nthreads] [--version]

Merge gpseq_fromfish outputs, add dataset and cell type information. The script
looks for the output in subfolders of the specified input directories. These
subfolders must be named as dataset_series, with series being in XXX format with
leading zeros (e.g., iJC001_001, iJC001_002, iJC002_001). Please, note that the
channel is enforced as lower-case by the merge operation.

The script will not only merge the input, but also produce a table of
informative homologue copy pairs features, if any pair is found in the input.

Example 1: output in current directory.
gpseq_fromfish_merge -m meta.tsv -i HAP1/dots_auto IMR90/dots_auto

Example 2: output to "/home/user/out" directory.
gpseq_fromfish_merge -m meta.tsv -i HAP1/dots_auto IMR90/dots_auto
        -o /home/user/out

optional arguments:
  -h, --help            show this help message and exit
  -m metadata, --meta metadata
                        Path to metadata table. Required columns: dataset,
                        series, channel, cell_line, probe_label.
  -i indir [indir ...], --indir indir [indir ...]
                        List of space-separated input folder paths with
                        gpseq_fromfish output as subfolders.
  -o outdir, --outdir outdir
                        Path to output folder, created if missing. Defaults to
                        current position.
  -a Z Y X, --aspect Z Y X
                        Physical size of Z, Y and X voxel sides. Default:
                        300.0 132.0 132.0
  -d sep, --delimiter sep
                        Column separator in input tables.
  -t nthreads, --threads nthreads
                        Number of threads to be used for parallelization.
                        Increasing the number of threads might increase the
                        required amount of RAM.
  --version             show program's version number and exit
```