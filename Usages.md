# Knowledge extraction and curation system

## Usage
### 1. Initiation

1-1. Create super user via "manage.py" using following command : "python manage.py createsuperuser".
Login admin site as super user and create user. 

> Notice : User Names consist of numeric values (e.g., 0001) are allowed in knowledge extraction and curation system. 

1-2. Login knowledge extraction and curation system through login form. 

![login](https://github.com/samizuno/lcp/wiki/image/login_r1.png "login")

After authification, screen transition to index will be occurred. 

![index](https://github.com/samizuno/lcp/wiki/image/index_r1.png "index")

1-3. Upload environmental factor dictionary to your database via "1. Upload environmental factor dictionary" function as followings. 

"environmental_factor_normalized_list.csv" : "Environmental factor normalized list" page.

1-4. Upload master file ("Master.csv") to your database via "Upload Master" function

### 2. Functions of knowledge extraction and curation system

2-1. First of all, create your project in "1.create projects".

![createp](https://github.com/samizuno/lcp/wiki/image/create_p_r1.png "create project")

2-2. Upload pdf formatted full-text literatures via "2.upload PDF files". 

![upload](https://github.com/samizuno/lcp/wiki/image/upload_r1.png "upload PDFs")

2-3. We can reserve job to extract full-text from PDFs in the "3.preprocess" function. The reserved job will be performed in sequential order by "preprocess.py". The extracted full-text will be stored in your database as splited by each sections. 

2-4. In the "4.tagging genetic factors", we can also reserve job to extract entities without environmental factors from literature. The reserved job will be performed in sequential order by "genetic_tagging_core.py". The extracted entities will be stored in database. 

2-5. Environmental factor is extracted via "5.tagging environmental factors" function.We can reserve job to extract environmental factors from row full-text. The reserved job will be performed in sequential order by "env_factor_taggind_core.py". The extracted environmental factors will also be stored in the database.
> Notice : Exact matching between terms within full-texts and entities in environmental factor dictionary is performed in "5.tagging environmental factors" function. 

2-6. The manual curation of extracted entities by NLP pipeline and their relations will be performed in the "6.curation" interface. 

![curation](https://github.com/samizuno/lcp/wiki/image/curation_r1.png "curation")

The entities recognized by NLP pipelines are shown as tagged in row-texts by colors in the upper side of interface. As this picture, gene and protein names are colored in red, genetic variations are in green, biological events are in yellowish green, environmental factors are in pink, phenotypes are in purple and entities tagged as multi-species are colored in yellow. 

We can choose the target of curation in this page. 

In the "Curation of tagged genetic factors", we can perform curation of entities without environmental factors. Curation of environmental factors will be performed in "Curation of tagged environmental factors". In the "Cutation of the relations between curated factors", relations of two entities will be curated. 

![curation1](https://github.com/samizuno/lcp/wiki/image/curation1_r1.png "curation1")

In the "Curation of tagged genetic factors" and "Curation of tagged environmental factors" page, extracted entities and their species are listed in lower side of this page. Curators will be perform curation using row text colored by species of recognized entities as followings;　

Push "Conform" if the correspondence of extracted entities and their species are correct. 
Push "Remove" if the correspondence are incorrect. Fix the correspondence in "Add tagged data" form (optional)

> In the "Curation of tagged environmental factors", either "Conform" and "Remove" button is available to a term. 

![add_entity](https://github.com/samizuno/lcp/wiki/image/add_entity_r1.png "add_entity")

![relation](https://github.com/samizuno/lcp/wiki/image/relation_r1.png "relation")

On the interface of "Curation of the relations between curated factors", candidates of relationships for all combinations of entities which is "Confirmed" in the function of "Curation of tagged genetic factors" or "Curation of tagged environmental factors" is shown.

The functions of "Cutation of the relations between curated factors" are as followings; 

*Remove entities from list to be used in the candidate of relations in "Remeve factors from all relations". 
*Add species of relations between two entities (e.g., associated) in "Add relation class". 
*In the "Extract relationships", the relations selected "Relation property" and ”Direction of relationships” with  set "Add to relationships" as "Add relation" are extracted. 

The extracted relations are added in "Alredy extracted relationships" list. This list is downloaded as csv format in the "Fetch relations" function in the "management progress of projects" interface. 

2-7. In the "Curate added environmental factors" interface, we can reflect manually extracted environmental factors in "Curation of tagged environmental factors" to environmental factor dictionary. 

![curate env 1](https://github.com/samizuno/lcp/wiki/image/curate_env_fact1_r1.png "curate_env_fact1")

We can also delete the entities of environmental factor dictionary. 
![curate env 2](https://github.com/samizuno/lcp/wiki/image/curate_env_fact2_r1.png "curate_env_fact2")