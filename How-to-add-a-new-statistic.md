Every file that starts with `stat-` in [src/](https://github.com/campos20/wca-statistics/tree/master/src) generates a page with statistics.

Create a python3 program and name the file stat-{foo}.py
This file must produce a dictionary `out` containing at least a keys named `title` and `table`
`table` is a list of lists and must contain the statistics info.
`title` is self explanatory, but it's also going to be used to create a link on the main page ([index](https://github.com/campos20/wca-statistics/blob/master/src/index.py)).
`out` might also contain the keys `labels` (for the table), `subtitle`, `explanation`
call the function `build_results` from [build_page.py](https://github.com/campos20/wca-statistics/blob/master/src/build_page.py).
Include `import sys`, get argv and pass to `build_results`.
If you run `python3 stat-{foo}.py page=true`, a page will be created inside pages/. Else, statistics are going to be shown in terminal.