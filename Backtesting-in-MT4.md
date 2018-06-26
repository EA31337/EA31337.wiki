# Windows

## Requirements

The following applications are required to be installed on your Windows PC:

- MetaTrader 4 platform - can be found on your broker website (e.g. [XM](https://www.xm.co.uk/mt4)).
- Install [7-Zip](http://www.7-zip.org/) or similar file archiver.

You need at least 5GB of free space on the drive.

## Manual method

Here are the steps to perform backtesting of the EA in MetaTrader 4 on Windows:

1. In order to download backtest dataset files, go to https://github.com/FX-Data, select historical data from the list for a symbol (such as [`FX-Data-EURUSD-DS`](https://github.com/FX-Data/FX-Data-EURUSD-DS)).
1. On the repo page, click on _releases_ tab and choose the year (e.g. [`2017`](https://github.com/FX-Data/FX-Data-EURUSD-DS/releases/tag/2017)).
1. Download all HST files (ending with `hst.gz`) from the list (consisting [OHLC data](https://en.wikipedia.org/wiki/Open-high-low-close_chart) for each timeframe indicated by minutes).
1. Download at least one FXT file (ending with `fxt.gz`) consisting tick data from the list. Ideally associated with the timeframe which you're going to use for testing. If you're not sure, choose `XXXYYY1_0.fxt.gz`, as it's going to be converted automatically for the right timeframe by the platform.

    <sup>Notes: You may use [_Linkclump_ Chrome extension](https://chrome.google.com/webstore/detail/linkclump/lfpjkncokllnfokkgpkobnkbkmelfefj) for easier multiple selection of the files.</sup>

1. When finished, open containing folder with the files.
1. Extract all files (with `.gz` extension). E.g. by selecting, then choosing _7-Zip_ (or similar tool) from the context menu (right click of the mouse) and _Extract Here_ from the context menu.

    <sup>Note: If _7-Zip_ is not present, make sure you install it first.</sup>

1. Locate and open the platform data folder.

    <sup>For example by running the MetaTrader terminal and select from the application menu: _File_, _Open Data Folder_ (leave the folder window open). Then quit the platform in order to avoid altering any existing files while moving them.</sup>

1. Now move all previously extracted HST files (`.hst`) to the `history/default` folder (replace/remove any existing files if required).

    <sup>Note: For easier selection, you may sort by _Type_. If you've multiple profiles setup in your platform, use your profile name instead of `default`.</sup>

1. Same way move all previously extracted FXT files to the `tester/history` folder (e.g. Cut and Paste).

    <sup>Note: In case your tick or timeframe data files gets polluted with your broker data while platform running and it's online, you may need to replace the files again.</sup>

1. Run the platform.
1. _Open Offline_ chart from _File_ menu to verify the existence and correct period of your tick data.

    <sup>Note: If not correct, you need to delete the existing FXT files from `tester/history` folder and copy/move the files again</sup>

1. Open _Strategy Tester_ from the _View_ menu (<kbd>Control</kbd>+<kbd>R</kbd>).
1. Configure the settings as suggested below and hit Start.

    - Select _EA_ and _Symbol_ (according to downloaded files such as `EURUSD`). Set Model to _Every tick_.
    - _Use date_ according to the downloaded period (or shorter).
    - Suggested Period is M15 or M30, but any other should work as well the same way.
    - For Spread, ideally, use between 10 and 20 points.
    - For _Expert properties_ use the default one unless you want to adjust or optimize it.

1. While running, check the progress by changing the tabs (_Results_, _Graph_ or _Journal_ for a log).
1. When finish, check the _Report_ for the results.
1. In case of any issues, check for any errors in the log file (_Journal_ tab).