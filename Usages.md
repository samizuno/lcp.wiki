# Literature Curation Pipeline

## Usage
### 1. Initiation

1-1. Create super user via "manage.py" using following command : "python manage.py createsuperuser".
Login admin site as super user and create user. 

> Notice : User Names consist of numeric values (e.g., 0001) are allowed in literature curation pipeline. 

1-2. Login Literature Curation Pipeline through login form. 

![login](https://github.com/samizuno/lcp/wiki/image/login.png "login")

After authification, screen transition to index will be occurred. 

![index](https://github.com/samizuno/lcp/wiki/image/index.png "index")

1-3. Upload environmental factor dictionary to your database via "1. Upload environmental factor dictionary" function as followings. 

"environmental_factor_list.csv" : "Environmental factor list" page. 
"environmental_factor_normalized_list.csv" : "Environmental factor normalized list" page.

1-4. Upload master file ("Master.csv") to your database via "Upload Master" function

### 2. Functions of Literature Curation Pipeline

2-1. First of all, create your project in "1.create projects".

![createp](https://github.com/samizuno/lcp/wiki/image/create_p.png "create project")

2-2. Upload pdf formatted full-text literatures via "2.upload PDF files". 

![upload](https://github.com/samizuno/lcp/wiki/image/upload.png "upload PDFs")

2-3. We can reserve job to extract full-text from PDFs in the "3.preprocess" function. The reserved job will be performed in sequential order by "preprocess.py". The extracted full-text will be stored in your database as splited by each sections. 

2-4. In the "4.tagging genetic factors", we can also reserve job to extract entities without environmental factors from literature. The reserved job will be performed in sequential order by "genetic_tagging_core.py". The extracted entities will be stored in database. 

2-5. Environmental factor is extracted via "5.tagging environmental factors" function. (なんて書いたらいいかわからないけど：environmental factor extractionは別のスクリプトではなく、lcp本体で行われる。）

> Notice : Please set keepalive time of http server over 5 or 10 minutes because this process takes long time. 

2-6. The manual curation of extracted entities by NLP pipeline and their relations will be performed in the "6.curation" interface. 

![curation](https://github.com/samizuno/lcp/wiki/image/curation.png "curation")

The entities recognized by NLP pipelines are shown as tagged in row-texts by colors in the upper side of interface. As this picture, gene and protein names are colored in red, genetic variations are in green, biological events are in yellowish green, environmental factors are in pink, phenotypes are in purple and entities tagged as multi-species are colored in yellow. 

We can choose the target of curation in this page. 

In the "Curation of tagged genetic factors", we can perform curation of entities without environmental factors. Curation of environmental factors will be performed in "Curation of tagged environmental factors". In the "Cutation of the relations between curated factors", relations of two entities will be curated. 

![curation1](https://github.com/samizuno/lcp/wiki/image/curation1.png "curation1")

In the "Curation of tagged genetic factors" and "Curation of tagged environmental factors" page, extracted entities and their species are listed in lower side of this page. Curators will be perform curation using row text colored by species of recognized entities as followings;　

Push "Conform" if the correspondence of extracted entities and their species are correct. 
Push "Remove" if the correspondence are incorrect. Fix the correspondence in "Add tagged data" form (optional)

![add_entity](https://github.com/samizuno/lcp/wiki/image/add_entity.png "add_entity")

![relation](https://github.com/samizuno/lcp/wiki/image/relation.png "relation")

The functions of "Cutation of the relations between curated factors" are as followings; 

"Remeve factors from all relations"では、関係性を抽出するための使用するentityを削除することができる。
"Add relation class"では、二つの因子の関係性を追加することができる（e.g., associatedなど). 
"Extract relationships"では、"Relation proparty"を選択し、”Direction of relationships”を選択し、"Add to relationships"を"Add relation"に設定した関係性が抽出される。抽出された関係性は、"Alredy extracted relationships"に追加される。ここで抽出された関係は、"management progress of projects"画面の"Fetch relations"でcsv形式でダウンロードすることができる。

2-7. "Curate added environmental factors"では、section 10のCuration of tagged environmental factorsで、手動で抽出したenvironmental factorをenvironmental factor dictionaryに反映させることができる。

![curate env 1](https://github.com/samizuno/lcp/wiki/image/curate_env_fact1.png "curate_env_fact1")

また、environmental factor dictionaryの中身のエントリを削除することもできる。
![curate env 2](https://github.com/samizuno/lcp/wiki/image/curate_env_fact2.png "curate_env_fact2")