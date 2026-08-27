Just various internal notes about developments. More of a scratch pad.

## Misc

You may want to enable some black plugin for the IDE, that saves time later

## Merging workflow
* reconsider if best practices are followed
    * all user input is copied
    * immutable public properties are marked with typing.Final
    * If a degree of freedom or a channel is referenced, it can be referenced by index or name.
* update changelog
* push and let github run all the actions successfully
  Alternatively and in additon, check building locally
  - install supported Python versions with uv
  - set up evironment with tox
  - run "$venv/bin/tox" inside wavepacket directory
* Run black and isort
* check locally documentation builds without errors
    - install texlive-latex-extra, dvipng
    - setup venv, install flit
    - checkout wavepacket branch, go there
    - $venv/bin/pip install -r docs/requirements.txt
    - $venv/bin/flit install --deps=production      # needed for executing the Jupyter notebooks
    - $venv/bin/python3 -m sphinx -T -b html -D language=en doc built_doc
* merge
* check: readthedocs compiles successfully and looks ok
* update issue, close

## Release workflow
* check version numbers are OK: Changelog, Source, Documentation
* go through the documentation and remove outdated information
* check code coverage if below 100%
* Run a type checker (preferably mypy or pyright) and solve problems that are not obviously numpy-dtype-related.
* tag the release
* build the packages: "${venv}/bin/flit build" builds under ./dist
* upload packages: "${venv}/bin/twine upload dist/* -> queries API key
* does it make sense to create a github release?
* announce:
    - wavepacket@python.org
    - MOLECULAR-DYNAMICS-NEWS@JISCMAIL.AC.UK
* Update version numbers: Changelog, Source, Documentation