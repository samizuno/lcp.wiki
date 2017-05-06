# Literature Curation Pipeline

## Installation

1. Install softwares below before install Literature Curation Pipeline.

 > Python 3.x (https://www.python.org)

 > Ruby (https://www.ruby-lang.org/en/)

 > Java (https://www.java.com/)

 > Nginx (https://nginx.org)

 > uWSGI (https://pypi.python.org/pypi/uWSGI)

 > Django (https://www.djangoproject.com/)
* We built Literature Curation Pipeline on Django version 2.0

 > Tmvar(http://www.ncbi.nlm.nih.gov/CBBresearch/Lu/Demo/tmTools/#tmVar)

 > Turku Event Extraction System(TEES)(http://jbjorne.github.io/TEES/)
(run configure.py)

 > Numpy (http://www.numpy.org) 

 > geniatagger(https://pypi.python.org/pypi/geniatagger-python/0.1)

2. After installation of softwares, move templates (lcp/templates) to your django templates folder.

3. Overwrite view.py, admin.py, forms.py, urls.py, models.py to your files of django folders.

4. Setting crontab as follows ;

 > */15 * * * * python /your path/genetic_tagging_core.py > /dev/null

 > */6 * * * * python /your path/preprocess_core.py > /dev/null

 > */20 * * * * python /your path/env_factor_normalizer.py > /dev/null

5. run "python /your path/manage.py syncdb"