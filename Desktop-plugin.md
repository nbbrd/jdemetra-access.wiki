1. _[Installing](#installing)_
2. _[Adding file data source](#adding-data-source)_
3. _[Browsing data source](#browsing-data-source)_
4. _[Configuring](#configuring)_
5. _[Troubleshooting](#troubleshooting)_

# Installing

This plugin requires [JDemetra+ 2.2.0 or later](https://github.com/jdemetra/jdemetra-app/releases).  

To install, download the [latest version of the plugin](https://github.com/nbbrd/jdemetra-access/releases/latest), 
launch JDemetra+, go to `Tools>Plugins>Downloaded>Add Plugins...` and complete the wizard.

# Adding data source

To add a new data source from a [file](./Supported-file-formats), right-click on the `Access Files` provider and select `Open`. This creates a dialog where you can to configure the following parameters:
1. `Database file`: the path to the MS Access database.
2. `Table name`: the name of the source table
3. `Dimension columns`: a comma-separated list of dimension columns
4. `Period column`: the name of the period column
5. `Value column`: the name of the value column
6. [optional] `Version column`: the name of the version column
7. [optional] `Label column`: the name of the label column

![Adding file](./assets/open_file.gif)

# Browsing data source

Browsing an Access data source is done the same way as other data sources.  

![Browsing web service](./assets/browse_file.gif)

# Configuring

# Troubleshooting
