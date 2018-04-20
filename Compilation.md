To compile the project, follow these steps:

1. Download or clone (recursively) this repository into platform's _MQL4/Experts_ folder, for example:

        git clone --recurse-submodules https://github.com/EA31337/EA31337.git


    <sup>Note: To open that folder, run platform and select *File, Open Data Folder* from the menu.</sup>

1. Symlink or copy _src/include/EA31337_ folder into _MQL4/Include_ folder.
1. Clone [`EA31337-classes`](https://github.com/EA31337/EA31337-classes) repository into _MQL4/Include_ folder.
1. Open the main `EA31337.mq4` file in *MetaEditor* and compile.

    <sup>Note: For MQL5, rename or copy the file to have `.mq5` extension.</sup>

1. In some cases (different branches/versions), you may also need to clone [`EA31337-strategies`](https://github.com/EA31337/EA31337-strategies) into _src/include/EA_ folder.

    <sup>Note: When downloading a ZIP file, it's missing the git submodules, so you need to clone it recursively.</sup>