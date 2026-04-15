Just various internal notes about developments. More of a scratch pad.

## Misc

You may want to enable some black plugin for the IDE, that saves time later

## Merging workflow
* reconsider if best practices are followed
    * all user input is copied
* update changelog
* push and let github run all the actions successfully
* Run black and isort
* check locally documentation builds without errors
    - install texlive-latex-extra, dvipng
    - setup venv, install flit
    - checkout wavepacket branch, go there
    - $venv/bin/pip install -r docs/requirements.txt
    - $venv/bin/flit install --deps=production      # needed for executing the Jupyter notebooks
    - $venv/bin/python3 -m sphinx -T -b html -D language=en doc built_doc
* Check everything builds:
  - install supported Python versions with uv, or does tox do this automatically?
  - set up evironment with tox
  - run "$venv/bin/tox" inside wavepacket directory
* merge
* check: readthedocs compiles successfully and looks ok
* update issue, close

## Release workflow
* check version numbers are OK: Changelog, Source, Documentation
* go through the documentation and remove outdated information
* Check test coverage
    - install wavepacket to new venv
    - pip install pytest coverage
    - $venv/bin/coverage run -m pytest test
    - $venv/bin/coverage report
    - result should be empty or inspected
* tag the release
* build the packages: "${venv}/bin/flit build" builds under ./dist
* upload packages: "${venv}/bin/twine upload dist/* -> queries API key
* does it make sense to create a github release?
* announce:
    - wavepacket@python.org
    - MOLECULAR-DYNAMICS-NEWS@JISCMAIL.AC.UK
* Update version numbers: Changelog, Source, Documentation