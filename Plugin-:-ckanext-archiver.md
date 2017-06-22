Installation
------------

To install ckanext-archiver:

#### 1. Activate your CKAN virtual environment:
```
easyckan exec
```

#### 2. Install the ckanext-archiver and ckanext-report Python packages into your virtual environment:
```
pip install -e git+http://github.com/datagovuk/ckanext-report.git#egg=ckanext-report
pip install -e git+http://github.com/ckan/ckanext-archiver.git#egg=ckanext-archiver
```

#### 3. Install the archiver dependencies:
```
pip install -r /usr/lib/ckan/default/src/ckanext-archiver/requirements.txt
pip install redis==2.10.1
```

#### 4. Now create the database tables:
```
paster --plugin=ckanext-report report initdb --config=/etc/ckan/default/development.ini
paster --plugin=ckanext-archiver archiver init --config=/etc/ckan/default/development.ini
```

#### 5. Enable plugins "archiver" and "report"

Add ``archiver report`` to the ``ckan.plugins`` setting in your CKAN config file.

``easyckan exec nano /etc/ckan/default/development.ini``


#### 6. Add Celery configuration
Edit ``development.ini`` and paste the follow in content below the ``[DEFAULT]`` line.

``easyckan exec nano /etc/ckan/default/development.ini``
```
[app:celery]
BROKER_BACKEND = redis
BROKER_HOST = redis://ckan-supervisor/1
CELERY_RESULT_BACKEND = redis
REDIS_HOST = 127.0.0.1
REDIS_PORT = 6379
REDIS_DB = 1
REDIS_CONNECT_RETRY = True
```


#### 7. Add Apache HTTP Server
``easyckan exec nano /etc/ckan/easyckan/plugins/archiver.sh``
```
#!/bin/bash
if [[ $(docker container ls | grep -i 'ckan-archiver') ]]; then
  docker run -d --net=easyckan --name ckan-archiver -p 8082:80 \
       -v "/var/lib/ckan/archiver":/usr/local/apache2/htdocs/ \
       httpd:2.4-alpine
fi
```


#### 8. Add Supervisor config file
Supervisor files should be placed in ``/etc/ckan/default/supervisor``.

Redis is a key-value database with content keeped in memory. Is used by ckanext-archiver throw Celery.

``easyckan exec nano /etc/ckan/easyckan/plugins/redis.supervisor``
```
[program:redis]
command=redis-server
```

``easyckan exec nano /etc/ckan/easyckan/plugins/archiver.supervisor``
```
[program:archiver]
command=/usr/lib/ckan/default/bin/paster --plugin=ckanext-archiver celeryd2 run all -c /etc/ckan/default/development.ini

[program:report]
command=/usr/lib/ckan/default/bin/paster --plugin=ckanext-report report generate --config=/etc/ckan/default/development.ini
```