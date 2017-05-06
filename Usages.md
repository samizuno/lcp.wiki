# Literature Curation Pipeline

## Usage
### 1. Initiation

1-1. Create super user via "manage.py" using following command : "python manage.py createsuperuser".
Login admin site as super user and create user. 

> Notice : User Names consist of numeric values (e.g., 0001) are allowed in literature curation pipeline. 

1-2. Login Literature Curation Pipeline through login form. 

![login](https://github.com/samizuno/lcp/wiki/image/login.png "login")

1-3. After authification, screen transition to index. 

![index](https://github.com/samizuno/lcp/wiki/image/index.png "index")

1-4. Literature Curation Pipelineを使う前に、"Functions for Administrater"の"1. Upload environmental factor dictionary"からenvironmental factor dictionaryをデータベースに格納する。"Environmental factor list"から、"environmental_factor_list.csv"を、"Environmental factor normalized list"から、"environmental_factor_normalized_list.csv"をアップロードする。"2. Upload master"から、"Master.csv"


### 2. Functions of Literature Curation Pipeline

2-1. First of all, create your project in "1.create projects".

![createp](https://github.com/samizuno/lcp/wiki/image/create_p.png "create project")

2-2. Projectを作成したあとは、"2.upload PDF files"で、PDFファイルをアップロードする。PMID is also required. 

![upload](https://github.com/samizuno/lcp/wiki/image/upload.png "upload PDFs")

2-3. "3.preprocess"でtext extraction from PDFsをreseavationすることができる。researvationされたjobは、cronで設定した間隔で、"preprocess.py"により順次実行される。抽出されたfull-textは、ページごとにデータベースに保存される。

2-4. "4.tagging genetic factors"で、environmental factor以外のentitiesをliteratureからextractするためのjobをresearvationすることができる。researvationされたjobは、cronで設定した間隔で、"genetic_tagging_core.py"により順次実行される。抽出されたentitiesは、データベースに保存される。

2-5. "5.tagging environmental factors"で、environmental factorを抽出する。environmental factorは押した瞬間に後ろで行われる。ある程度時間のかかるプロセスなので、サーバーのレスポンスタイムを10分くらいに設定しておいたほうが無難。

2-6. "6.curation"で、NLP pipelineにより抽出されたentities and their relationsのmanual curationを行うことができる。

![curation](https://github.com/samizuno/lcp/wiki/image/curation.png "curation")

curationページの上部には、選択した論文のページごとにrow-textに対して、entitiesが種類ごとに色付けされて表示される。画像のように、gene and protein nameは赤、genetic variationsは緑色で、Biological eventは黄緑色で、environmental factorはピンクでPhenotypeは、パープルで、複数の種類の因子にタグ付けされたentityは黄色で色付けされる。

![curation1](https://github.com/samizuno/lcp/wiki/image/curation1.png "curation1")

curationページの下部には、extracted entitiesとその種類がlistとなっている。curatorは、上部のcolored row textを参照しながら、extracted entitiesについて、種類が正しければ"Conform"、違っていれば"remove"し、手動で、ページ下部の"Add tagged data"にて、entityを追加する。

![add_entity](https://github.com/samizuno/lcp/wiki/image/add_entity.png "add_entity")

また、extracted entityが必要なければ、"remove"したまま何もしなくてよい。

Page tableにて、ページを選択できるし、"Next Page", "Previous Page"を選択すると、次ページ、前ページに遷移できる。

ページ上部の

"Curation of tagged genetic factors|Curation of tagged environmental factors|Cutation of the relations between curated factors"では、curationを行うターゲットを選択することができる。

"Curation of tagged genetic factors"では、environmental factor以外のentity、Curation of tagged environmental factorsでは、environmental factorに対するcurationを行うことができる。

"Cutation of the relations between curated factors"では、2つのtermの間の関係をcurationすることができる。

![relation](https://github.com/samizuno/lcp/wiki/image/relation.png "relation")

"Cutation of the relations between curated factors"の機能は、他の二つとは少し異なっており、ページ下部の

"Remeve factors from all relations"では、関係性を抽出するための使用するentityを削除することができる。"Add relation class"では、二つの因子の関係性を追加することができる（e.g., associatedなど). "Extract relationships"では、"Relation proparty"を選択し、”Direction of relationships”を選択し、"Add to relationships"を"Add relation"に設定した関係性が抽出される。抽出された関係性は、"Alredy extracted relationships"に追加される。ここで抽出された関係は、"management progress of projects"画面の"Fetch relations"でcsv形式でダウンロードすることができる。

2-7. "Curate added environmental factors"では、section 10のCuration of tagged environmental factorsで、手動で抽出したenvironmental factorをenvironmental factor dictionaryに反映させることができる。

![curate env 1](https://github.com/samizuno/lcp/wiki/image/curate_env_fact1.png "curate_env_fact1")

また、environmental factor dictionaryの中身のエントリを削除することもできる。
![curate env 2](https://github.com/samizuno/lcp/wiki/image/curate_env_fact2.png "curate_env_fact2")