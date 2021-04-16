# Quick start

**NOTE** The directories and paths in this tutorial have no spaces and ASCII only by default

- This tutorial uses Kettle pdi-ce-7.0.0.0-25 version
- The development and deployment environments used in this tutorial are all Windows systems

# Install KPT

Clone KPT to a local directory, and you will see the following main directories:

```
├─data-integration  Kettle engine placeholder directory
├─default           default resource library
├─doc               document
├─samples           example
├─tool              tool
├─Linux             script
└─Windows           script
```

1. Enter the `tool` directory and run the `INIT_KPT.bat`/`INIT_KPT.sh` script.
2. During the running of the script, the user will be asked to provide **KPT workspace directory**, which is the installation directory of KPT, usually called **workspace**
Drag an **empty directory** to this script and press Enter.
3. After this script requires the user to provide the **kettle engine path** during the step of **link PDI path**,
It is the Kettle engine directory, usually a directory named `data-integration`, just drag the Kettle engine directory to this script and press Enter.
4. When the script does not prompt an error, the installation is complete.

After installation, you will get a structure similar to the KPT directory, but these directories are all virtual link directories
```
├─data-integration     Kettle engine link directory
├─default              default repository link directory
├─tool                 tool link catalog
├─Linux                script when use linux system
└─Windows              script when use windows system
```

**Note** The working directory is a directory used to develop Kettle. In addition to the above directories, it will also contain various projects developed later.


# Generate KPT project

1. Enter the **working directory** `tool/` directory and run the `INIT_PROJECT.bat`/`INIT_PROJECT.sh` script.
2. Fill in the project name and press Enter to confirm.
3. After the execution is complete, the **Project Directory** will pop up automatically.


# Develop KPT project

1. Enter a **Project Directory** and you can find the script `RUN_SPOON.bat`/`RUN_SPOON.sh` to run.
2. Enter the Kettle Spoon interface, which will automatically connect to the project's repository by default.
3. Enter development.

s
# Package KPT project

1. Enter the **work directory** `tool/` directory, and run the `PACKAGE_DEPLOY_PATH.bat`/`PACKAGE_DEPLOY_PATH.sh` script.
2. Drag the **Project Directory** into the script and press Enter to confirm.
3. After the execution is completed, a zip compressed package with the name of **Project Directory** as the prefix will be automatically generated.


# Deploy KPT project

The structure of the deployment directory is the same as the **working directory**:
```
├─data-integration     Kettle engine directory
└─?                    A project directory
```

1. Unzip the package file of the KPT project to the deployment directory to make the project directory and the engine directory level.
2. Just run the flow script in the KPT project directory.

**Note** Different scripts will be run for different usage procedures.