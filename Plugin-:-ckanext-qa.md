## ckanext-qa

#### 1. Install the ckanext-qa, dependences and create database tables
```
pip install -e git+http://github.com/ckan/ckanext-qa.git#egg=ckanext-qa
pip install -r ckanext-qa/requirements.txt
paster --plugin=ckanext-qa qa init --config=/etc/ckan/default/development.ini
```

#### 2. Enable on config file
Add qa to the ckan.plugins setting BEFORE archiver in your CKAN config file (by default the config file is located at /etc/ckan/default/production.ini).

#### 3. Restart EasyCKAN
```
easyckan repair
```