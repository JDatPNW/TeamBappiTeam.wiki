# Data Acquisition Modules

## Webtoon combiner (webtoon_combiner.py)

This Python script combines seperate images obtained with <b>[Webtoon-Downloader](https://github.com/Zehina/Webtoon-Downloader)</b>.<br>
We created a test dataset using <b>[ComicPanelSegmentation](https://github.com/reidenong/ComicPanelSegmentation)</b> on combine images.

### Prerequisites

- Python 3.x
- pillow
- numpy
- tqdm

### Usage

```bash
python webtoon_combiner.py --filepath <file_path> --outputpath <int:output_path> --start <int:start_episode> --end <end_episode> --all <True/False> --combine <int:Unit to combine imgs with> --remove <True/False>
```

- --filepath: Directory where imgs are saved by using Webtoon-Downloader.
- --outputpath: Directory where to save the combine imgs.
- --start: Episode to start combine.
- --end: Episode to end combine.
- --all: Whether to combine all.
- --combine: Unit to combine imgs with.
- --remove: Whether to remove the original imgs.

## YouTube Video Dataset Creator (yt_out.py)

This Python script captures frames from YouTube videos and creates a dataset of images. It supports both single video links and entire YouTube playlists.

### Prerequisites

- Python 3.x
- OpenCV
- VidGear
- Requests

Install the required libraries using:

```bash
pip install opencv-python vidgear requests
```

### Usage
Clone the repository or download the script. (see README in root folder of repository)

Run the script with the following command-line arguments:

```bash
python script_name.py --videolink <file_path> --destination <output_path> --quality <video_quality> --frameskip <frame_skip> --outputsize <resize_percentage> --showframe <True_or_False>
```

None of the arguments are necessary and will revert to the defaults if not specifically passed to the script!
- --videolink: Path to a file containing YouTube video URLs (default: './yt_input.txt').
- --destination: Target path to save images (default: './yt_out').
- --quality: Video quality, choose from 'best', 'worst', or a specific resolution (default: 'worst').
- --frameskip: Capture every n-th frame (default: 10).
- --outputsize: Resize percentage of the original frame (default: 1).
- --showframe: Display each frame during processing (default: False).

The script will process the specified video links, capture frames, and save them to the destination folder.

### Examples

#### Running the script
```bash
python script_name.py --videolink ./my_video_list.txt --destination ./output_folder --quality best --frameskip 5 --outputsize 0.8 --showframe True
```

#### Input File example

yt_input.txt
```
https://www.link.to.youtube.video.com
https://www.link.to.youtube.playlist.com
https://www.link.to.youtube.playlist.com
https://www.link.to.youtube.video.com
```

### Acknowledgments
- [OpenCV](https://opencv.org/)
- [VidGear](https://abhitronix.github.io/vidgear/)
- [Requests](https://docs.python-requests.org/en/latest/)
- [youtube-frame-capture](https://github.com/qaixerabbas/youtube-frame-capture)
- [YTPlaylistParser.py](https://gist.github.com/Axeltherabbit/5b147d508faf1b5cd735a52bd916b1e4)

Feel free to customize the script according to your needs!


## Image Processing Script
### Overview
This script processes a collection of images by applying various transformations, including cropping, resizing, and mirroring. The script is designed to be run from the command line, allowing users to customize parameters such as input and output paths, thresholds, and target dimensions.

### Requirements
- Python 3.x
- PIL (Python Imaging Library)
- NumPy

### Usage
Install the required dependencies:

```bash
pip install pillow numpy
```
Run the script from the command line with optional arguments:

```bash
python image_processing_script.py --inputpath [path/to/input/folder] --destination [path/to/output/folder] --threshold [threshold_value] --cropx [target_width] --cropy [target_height] --height_modifier [height_modifier_value]
```
### Command-line Arguments
- --inputpath: Path to the folder containing the original image data. Default is ../data/.
- --destination: Target path to save modified images. Default is ../mod_data/.
- --threshold: Threshold for black and white conversion. Default is 20.
- --cropx: Target width for cropping. Default is 64.
- --cropy: Target height for cropping. Default is 96.
- --height_modifier: Modifier for adjusting the new height during resizing. Default is 1.5.

NOTE: The height modifier is tricky and can cause issues if not used correctly, play with this if too much data is of the wrong dimensions and is not saved

### Example
``` bash
python image_processing_script.py --inputpath ../sample_images/ --destination ../output_images/ --threshold 30 --cropx 80 --cropy 120 --height_modifier 2.0
```
##### In this example:

- Input images are located in the '../sample_images/' folder.
- Processed images will be saved in the '../output_images/' folder.
- The threshold for black and white conversion is set to 30.
- The target width for cropping is 80.
- The target height for cropping is 120.
- The height modifier during resizing is set to 2.0.


### Output
The script processes each image in the input folder according to the specified parameters and saves the results in the output folder. The modified images are saved with file names in the format image{i}.jpg and image{i}_mirror.jpg.

