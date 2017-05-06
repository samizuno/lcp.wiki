# Literature Curation Pipeline

## Usage

1. Super userをmanage.pyから作成する。作成したSuper userでadminサイトにログインし、userを作成する。
> User Nameは数字 (0001など）しか利用できないようになっている

2. Literature Curation Pipelineのindexからログインを行う

![login](https://github.com/samizuno/lcp/wiki/image/login.png "login")

3. Login後、それぞれの機能を選択する画面に遷移する

![index](https://github.com/samizuno/lcp/wiki/image/index.png "index")

4. First of all, create your project in "1.create projects".

![createp](https://github.com/samizuno/lcp/wiki/image/create_p.png "create project")

5. Projectを作成したあとは、"2.upload PDF files"で、PDFファイルをアップロードする。PMID is also required. 

![upload](https://github.com/samizuno/lcp/wiki/image/upload.png "upload PDFs")

6. "3.preprocess"でtext extraction from PDFsをreseavationすることができる。researvationされたjobは、cronで設定した間隔で、"preprocess.py"により順次実行される。抽出されたfull-textは、ページごとにデータベースに保存される。

7. "4.tagging genetic factors"で、environmental factor以外のentitiesをliteratureからextractするためのjobをresearvationすることができる。researvationされたjobは、cronで設定した間隔で、"genetic_tagging_core.py"により順次実行される。抽出されたentitiesは、データベースに保存される。

8. 