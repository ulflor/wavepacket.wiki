Just various internal notes about developments. More of a scratch pad.

Merging workflow:
* update changelog
* push and let github run all the actions successfully, let readthedocs compile successfully
* check locally documentation builds without errors
    - install texlive-latex-extra, dvipng
    - setup venv, install flit
    - checkout wavepacket branch, go there
    - $venv/bin/flit install --deps all
    - $venv/bin/sphinx-build doc/ built-doc
* merge
* update issue, close