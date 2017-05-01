# Literature Curation Pipeline

## Installation

1. Install softwares below before install Literature Curation Pipeline.

 > Django (https://www.djangoproject.com/)

 > mod_wsgi (https://pypi.python.org/pypi/mod_wsgi)

 > PostgreSQL(http://www.postgresql.org/)

 > Apache(https://httpd.apache.org/)

 > Psycopg2(https://pypi.python.org/pypi/psycopg2)

 > geniatagger(https://pypi.python.org/pypi/geniatagger-python/0.1)

 > Tmvar(http://www.ncbi.nlm.nih.gov/CBBresearch/Lu/Demo/tmTools/#tmVar)

 > Turku Event Extraction System(TEES)(http://jbjorne.github.io/TEES/)

2. After installation of softwares, move templates (lcp/templates) to your django templates folder.

3. Overwrite view.py, admin.py, forms.py, urls.py, models.py to your files of django folders.

4. Setting crontab as follows ;

 > */15 * * * * python /your path/genetic_tagging_core.py > /dev/null

 > */6 * * * * python /your path/preprocess_core.py > /dev/null

 > */20 * * * * python /your path/env_factor_normalizer.py > /dev/null

5. run "python /your path/manage.py syncdb"