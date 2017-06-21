### Install ckanext-harvest

```
easyckan exec
pip install -e git+https://github.com/ckan/ckanext-harvest.git#egg=ckanext-harvest
cd /usr/lib/ckan/default/src/ckanext-harvest/
pip install -r pip-requirements.txt
paster --plugin=ckanext-harvest harvester initdb --config=/etc/ckan/default/development.ini
```


``easyckan exec nano /etc/ckan/default/development.ini``
```
ckan.plugins = harvest ckan_harvester [...]
```
```
# Harvest 
ckan.harvest.mq.type = redis
ckan.harvest.mq.hostname = ckan-supervisor

```


#### 7. Add Supervisor config file
Supervisor files should be placed in ``/etc/ckan/default/supervisor``.

Redis is a key-value database with content keeped in memory. Is used by ckanext-archiver throw Celery.

``easyckan exec nano /etc/ckan/default/supervisor/harvest.conf``
```
[program:harvest-gather]
command=/usr/lib/ckan/default/bin/paster --plugin=ckanext-harvest harvester gather_consumer --config=/etc/ckan/default/development.ini

[program:harvest-fetch]
command=/usr/lib/ckan/default/bin/paster --plugin=ckanext-harvest harvester fetch_consumer --config=/etc/ckan/default/development.ini

```