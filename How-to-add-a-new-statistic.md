When running `python3 src/index.py`, every `.html` file that starts with `stat-` is going to be listed in the main page. So what it takes is to create a file with the content of the statistics named `stat-{foo}.html`.

This is the process followed is order to use the automated page creation available.
Every file that starts with `stat-` in [src/](https://github.com/campos20/wca-statistics/tree/master/src) generates a page with statistics (a `stat-{foo}.html`).

1. Create a python3 program and name it `src/stat-{foo}.py`
1. This file must produce a dictionary `out` containing at least a keys named `title` and `table`
1. `table` is a list of lists and must contain the statistics info.
1. `title` is self explanatory, but it's also going to be used to create a link on the main page ([index](https://github.com/campos20/wca-statistics/blob/master/src/index.py)).
1. `out` might also contain the keys `labels` (for the table), `subtitle`, `explanation`
1. Call the function `build_results` from [build_page.py](https://github.com/campos20/wca-statistics/blob/master/src/build_page.py) and run `build_results(stat, args)` where `stat` is the dictionary mentioned, `args = sys.argv`.
1. If you run `python3 stat-{foo}.py page=true`, a page will be created inside pages/. Else, statistics are going to be shown in terminal.