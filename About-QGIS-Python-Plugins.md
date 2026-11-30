Source: https://docs.qgis.org/3.44/en/docs/pyqgis_developer_cookbook/plugins/index.html
QGIS Python API: https://www.qgis.org/pyqgis/master/

(Python plugin vs.) Processing plugin
* better integration within QGIS
* additional functionality (can be run as the modeler or the batch processing interface)

## Main Steps:
1. Idea: Have an idea about what you want to do with your new QGIS plugin.
2. Setup: Create the files for your plugin. Depending on the plugin type, some are mandatory while others are optional
3. Develop: Write the code in appropriate files
4. Document: Write the plugin documentation
5. Optionally: Translate: Translate your plugin into different languages
6. Test: Reload your plugin to check if everything is OK
7. Publish: Publish your plugin in QGIS repository or make your own repository as an “arsenal” of personal “GIS weapons”.

## File Structure and Components
#### required
* `metadata.txt`: general info (16.1.2.1)
* `__init__.py`: initialization (16.1.2.2)
* `LICENSE`: if plugin were to be published in the QGIS PLugins Directory.
#### core
* `main.py`: plugin class. Loads (registers the provider with QGIS) and unloads plugin ("having a provider" = being in a searchable list of tools in Processing Toolbox). 
* `main_provider.py`: creates a group and its list of algorithms in the Processing Toolbox. Edit only to add new algorithms to the group. 
* `main_algorithm.py`: does the actual work (one algorithm).
> `initAlgorithm(self, config)`: defines intputs and output 
> `processAlgorithm(self, parameters, context, feedback)`: where the actual process takes place

#### nice-to-have
* `README`
* icon

#### optional 
* `il8n` folder: stores all translation file (16.1.4) 
> use Qt Linguist to create:
> .pro file - project file
> .ts file - translation file
> .qm file - compiled .ts file used by QGIS
> (Alt: translate using Makefile)
* `help`folder: a template for building HTML documentation with Sphinx
* `test` folder: example unit-test scaffolding. Test using QGIS's Python: Starts QGIS app, start the Processing framework, register provider, ... [To-do: write new tests calling `processing.run(...)`]
* `script`: shell helpers for translations (`update-strings.sh`,`compile-strings.sh`) and running tests (`run-env-linux.sh`)
* `Makefile`: build-and-deploy helper that copies/packages the plugin with one command
* `pb_tool.cfg`:settings file for `pb_tool`. Build-and-deploy helper that copies/packages the plugin with one command
* `pylintrc`: settings for the code-style checker pylint
* `form.ui`: custom GUI created by Qt Desginer.

## IDE Configurations
handling dependencies 

## Release and Update
To-Do: check 16.1.6.2 - qgis-plugin-ci

## Testing and Debugging
Plugin Reloader - easy QGIS reload
python - all the classes of installed plugins accessible using python (handy for debugging)

## Functionalities
### Log message (error messages)
* Plugin comes with a log window - errors, log messages etc.(e.g. log and progress bar with `feedback.pushInfo()`)
* A seperate tab for plugins loading in Log Messages Panel

### Progress log
### Translation
change the language (Settings ► Options ► General) and restart QGIS

* list
** ** bald
_ _ italic
1. list
`` code