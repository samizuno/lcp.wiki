# Literature Curation Pipeline

## Installation

1. Install softwares below before install Literature Curation Pipeline.

 * Python 3.x (https://www.python.org)

 * Ruby (https://www.ruby-lang.org/en/)

 * Java (https://www.java.com/)

 * Nginx (https://nginx.org)

 * uWSGI (https://pypi.python.org/pypi/uWSGI)

 * Django (https://www.djangoproject.com/)
 > We built Literature Curation Pipeline on Django version 2.0

 * Cermine (https://github.com/CeON/CERMINE)

 * Tmvar(http://www.ncbi.nlm.nih.gov/CBBresearch/Lu/Demo/tmTools/#tmVar)

 * Turku Event Extraction System(TEES)(http://jbjorne.github.io/TEES/)
> Perform "python2 configure.py" to install models, corpus and preprocessing tools before setup setting.py at section 3.   

 * Numpy (http://www.numpy.org) 

 * geniatagger-python(https://github.com/d2207197/geniatagger-python)

 * geniatagger(http://www.nactem.ac.uk/GENIA/tagger/)

 * NLTK (https://pypi.python.org/pypi/nltk)

2. After installation of softwares, set core files of Literature Curation Pipeline (i.e., templates, view.py, admin.py, forms.py, urls.py, models.py, wsgi.py, preprocess.py, genetic_tagging_core.py and env_factor_normalizer.py) to your django folder.

3. Setup "setting.py" and "wsgi.py" to fit your computational environment. 

4. Setting crontab as follows ;

 > */15 * * * * python /your path/genetic_tagging_core.py > /dev/null

 > */6 * * * * python /your path/preprocess_core.py > /dev/null

 > */20 * * * * python /your path/env_factor_normalizer.py > /dev/null

5. run "python manage.py makemigrations" and "python manage.py migrate" to setup database.

6. Lunch Http server with Django wsgi (e.g., uwsgi --http :8000 --module lcp.wsgi)