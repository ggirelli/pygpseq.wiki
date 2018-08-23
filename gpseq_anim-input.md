
The `gpseq_anim` (**GPSeq** **an**alysis of **im**ages) script analyzes a multi-condition GPSeq image dataset. Run `gpseq_anim -h` for more details.

### Prepare your data

Given that GPSeq is a multi-condition experiment, the tool requires the path to an input folder, which contains one sub-folder per condition. The condition folders contain the tiff images.

For example, in a classical experiment with 6 conditions, the expected input directory structure would be the following:

```bash
inputDirectory
 + 1min
   - dapi.channel001.series001.tif
   - ...
   - cy5.channel002.series002.tif
   - ...
 + 5min
   - ...
 + 10min
   - ...
 + 15min
   - ...
 + 30min
   - ...
 + overnight
   - ...
```

In the example, the path to `inputDirectory` should be provided. In the case in which the input directory does not contain any sub-folders with tiff files matching the tiff pattern (see advanced options below), an error will be triggerd and the execution will be halted.
