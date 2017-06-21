Installation
------------

To install ckanext-archiver:

1. Activate your CKAN virtual environment:
```
easyckan exec
```

2. Install the ckanext-archiver and ckanext-report Python packages into your virtual environment:
```
pip install -e git+http://github.com/datagovuk/ckanext-report.git#egg=ckanext-report
pip install -e git+http://github.com/ckan/ckanext-archiver.git#egg=ckanext-archiver
```

3. Install the archiver dependencies:
```
pip install -r /usr/lib/ckan/default/src/ckanext-archiver/requirements.txt
```

4. Now create the database tables:
```
paster --plugin=ckanext-archiver archiver init --config=/etc/ckan/default/development.ini
paster --plugin=ckanext-report report initdb --config=/etc/ckan/default/development.ini
```

4. Add ``archiver report`` to the ``ckan.plugins`` setting in your CKAN
   config file (by default the config file is located at
   ``/etc/ckan/default/development.ini``).

5. Add Supervisor config file to ``/etc/ckan/default/supervisor``.