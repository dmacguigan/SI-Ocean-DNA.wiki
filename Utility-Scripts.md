# [recursiveRenameFiles.sh](https://github.com/dmacguigan/SI-Ocean-DNA/blob/main/scripts/utils/recursiveRenameFiles.sh)

Script to batch rename many files. Can replace all or part of the file names. Runs on all files recursively within the specified directory (second argument).

Requires the util-linux [rename](https://manpages.debian.org/stretch/util-linux/rename.ul.1.en.html) tool.

> [!WARNING]
> PLEASE consider making a backup of the target directory before running this script

Script takes 2 arguments:
1) tab-delimited text file with two columns, first column is old string in file names, second column is new string in file names
2) directory to recursively search

usage: `recursiveRenameFiles.sh NAMES_FILE.txt /PATH/TO/DIRECTORY/TO/SEARCH`

# [recursiveReplaceStrings.sh](https://github.com/dmacguigan/SI-Ocean-DNA/blob/main/scripts/utils/recursiveReplaceStrings.sh)