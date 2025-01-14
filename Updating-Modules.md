## Updating Modules
Arches doorstep works with modules. These modules are run as a process to check and analyse the data and return any errors.
By the functionality into different modules we are able to import different dependencies and only run the checks that are needed for a particular step.

The modules are stored in the arches_doorstep repo in inbuilt_processors.


To add a new module you will need to:


1. Create the module in the inbuilt_processors directory

2. Open `arches_doorstep/apps.py` and add `arches_doorstep.inbuilt_processors.your_processeor` to the inbuilt processors list.

3. Open `crimson/settings.py` and find the `ARCHES_DOORSTEP_INI`

4. Add your processor to this list:

```python
	ARCHES_DOORSTEP_INI = {
		"definitions": {
			"my_processor": {
				"module": "arches_doorstep.inbuilt_processors.resource_checker",
				"configuration": {"include": ["mapping"]}
			}
		}
	}
```

Here we define our module and and configuration. This configuration allows us to pass through initial data that can be called using the `mapping` string


5. If you have added any additional dependencies within the module you will also need to update the project with these. Open `pyproject.toml` in both the crimson and arches_doorstep directories.

6. Find the dependencies and add your new ones to the list


```toml
	dependencies = [
	    'ltldoorstep @ git+https://github.com/flaxandteal/doorstep#development',
	    'shapely',
	    'geojson_utils',
	    'geopandas',
	    'scipy',
	    'arches>=7.6.0,<7.7.0',
	    'fuzzywuzzy>=0.18.0',
	    'rapidfuzz>=3.11.0',
	]
```


7. You will then need to rebuild your containers:


```
make docker-compose CMD="build"
```
