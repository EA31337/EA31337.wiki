## Requirements

The following applications are required to be installed on your Windows PC:

- MetaTrader 4 platform - can be found on your broker website (e.g. [XM](https://www.xm.co.uk/mt4)).
- Install [7-Zip](http://www.7-zip.org/).

You need at least 5GB of free space on the drive.

## Steps for Windows OS

Here are the steps to perform backtesting of the EA in MetaTrader4 on Windows:

1. Go to https://github.com/FX31337 and select historical data from the list for a symbol (e.g. [`FX-BT-Data-EURUSD-DS`](https://github.com/FX31337/FX-BT-Data-EURUSD-DS)).
1. On _historical data_ page, click on releases tab and select the year (e.g. [`2017`](https://github.com/FX31337/FX-BT-Data-EURUSD-DS/releases/tag/2017)).
1. Download all `.gz` files from the list for the given year and timeframes (mainly `hst.gz` and `fxt.gz`).

    <sup>Notes: Last two source code files can be ignored. You may use [_Linkclump_ Chrome extension](https://chrome.google.com/webstore/detail/linkclump/lfpjkncokllnfokkgpkobnkbkmelfefj) for easier multiple selections.</sup>

1. When finished, open containing folder with the files.
1. Select all files with `hst.gz` extension, right click of the mouse and select _7-Zip_ and _Extract Here_ from the context menu.

    <sup>Note: If _7-Zip_ is not present, make sure you install it first. Above step should extract compressed files (two types: FXT - tick data, HST - timeframe data).</sup>

1. Do the same for the files with `fxt.gz` extension, however, you can only choose one file such as `XXXXXX1_0.fxt.gz`, otherwise, each file would require 1G of space.

    <sup>Note: The number in the filename means the timeframe in minutes. You need only one FXT file, but all HST.</sup>
1. Run the platform and select from the application menu: _File_, _Open Data Folder_ (leave the folder window open).
1. Quit the platform in order to avoid altering any existing files while moving them.
1. Now move all extracted HST files under `history/default` data folder (replace or remove any existing HST files).

    <sup>Note: For easier selection, sort by _Type_. If you've multiple profiles setup in your platform, replace `default` with name of your profile.</sup>

1. Remove any existing FXT files under `tester/history` data folder, then extract all FXT files to that folder.

    <sup>Note: In case your tick or timeframe data files gets polluted with your broker data by the platform while online, you may need to replace the files again.</sup>

1. Run the platform.
1. You can verify the existence of your tick data and its period by selecting _File_ and _Open Offline_ from the menu.

    <sup>Note: To delete the existing historical data, you need to find the corresponding FXT files (in `tester/history`), then remove and copy them again.</sup>

1. Open _Strategy Tester_ from the _View_ menu (Control+R).
1. Configure the settings as suggested below and hit Start.

    - Select _EA_ and _Symbol_ (according to downloaded files such as `EURUSD`). Set Model to _Every tick_.
    - _Use date_ according to the downloaded period (or shorter), otherwise, you'll get the data error.
    - Suggested Period is M30. For Spread, ideally, use 10.
    - Expert properties use the default one unless you want to adjust or optimize it.

1. While running, check the progress by changing the tabs (_Results_, _Graph_ or _Journal_ for a log).
1. When finish, check the _Report_ for the results.
1. In case of any issues, check for any errors in the log file (_Journal_ tab).