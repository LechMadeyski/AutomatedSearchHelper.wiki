Application by default runs on [http://127.0.0.1:5000](http://127.0.0.1:5000)

# Downloading articles

Downloading articles may take a long time, even about 30s per article, that's why there are two ways of initiating download.

### Downloading using scripts

Downloading using scripts is recommended when one intends to download large number of files. To do it you shall type following command:

`$ run_articles_download.py --doi_list=DOI_LIST --output_articles=SERVER_WORKSPACE_DIRECTORY/.server_files/articles`


Where DOI_LIST is a `csv` file used for download and `SERVER_WORKSPACE_DIRECTORY` is a directory where `flask run` was called.

### Downloading using web-ui

To download using web-ui one has to visit [http://127.0.0.1:5000/upload](http://127.0.0.1:5000/upload) and select articles `csv` file and either finder as a txt file or as a text.
![Upload view](images/upload_view.png)


Warning! This may take a long time, and a web browser will show page loading only. It is recommended to use this way if it is expected that only few new articles will be downloaded (e.g. after using script)

# Account management

# Viewing articles