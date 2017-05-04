# Literature Curation Pipeline

## Installation

1. Install softwares below before install Literature Curation Pipeline.

 > Ruby (via yum)

 > Python 3.x (https://www.python.org)

 > Java (via yum)

あとでかえておく
 > Apache(https://httpd.apache.org/)

version 2.0で動作確認済み
 > Django (https://www.djangoproject.com/)

あとでかえておく
 > mod_wsgi (https://pypi.python.org/pypi/mod_wsgi)

 > geniatagger(https://pypi.python.org/pypi/geniatagger-python/0.1)

 > Tmvar(http://www.ncbi.nlm.nih.gov/CBBresearch/Lu/Demo/tmTools/#tmVar)

 > Turku Event Extraction System(TEES)(http://jbjorne.github.io/TEES/)
(run configure.py)
TEES-master/Tools/BANNER.pyの256行目の
    exitCode = subprocess.call(args)
を
    exitCode = subprocess.call(args, shell=True)
と変更する必要あり
2. After installation of softwares, move templates (lcp/templates) to your django templates folder.

3. Overwrite view.py, admin.py, forms.py, urls.py, models.py to your files of django folders.

4. Setting crontab as follows ;

 > */15 * * * * python /your path/genetic_tagging_core.py > /dev/null

 > */6 * * * * python /your path/preprocess_core.py > /dev/null

 > */20 * * * * python /your path/env_factor_normalizer.py > /dev/null

5. run "python /your path/manage.py syncdb"