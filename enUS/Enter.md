# Enter

There are interface (Spoon) and command line (Kitchen, Pan) methods to run Kettle transformations and jobs.

The Kettle project built with KPT is run through a command line script, usually through the `flow.UseProfileConfigRun` script, passing *environment configuration (profile)* parameters to the script to activate the *environment configuration (profile)* to determine the transformation or job.

The following variables are used to determine the transformation or job to run

- Config.Main.Job.Path
- Config.Main.Job.Name
- Config.Main.Transformation.Name

These special variables are the **run enter**.

 **run enter** needs to be defined in the `config` file, *Environment configuration (profile)* and **run enter** to achieve multiple run entries, usually each independent job or transformation should define one **run enter**.

Example: `config` supports multiple file formats, this is a typical xml, and its run enter is `TestRun` transformation or job under the `/test` directory

```xml
<config>
	<project name="default">
		<cfg key="Name">PDI project:default(use xml in rep dir)</cfg>
		<cfg key="Repository">default</cfg>
		<cfg key="Version">1.0test</cfg>
		<cfg key="Url">unknown</cfg>
		<cfg key="ExitFlag">false</cfg>
		<cfg key="DebugMode">true</cfg>
		<cfg key="UseStatus">true</cfg>
		<cfg namespace="Config.Time" key="StartTime">2000-01-01</cfg>
		<cfg namespace="Config.Time" key="EndTime">3000-01-01</cfg>
		<cfg namespace="Config.Main.Job" key="Path">/test</cfg>
		<cfg namespace="Config.Main.Job" key="Name">TestRun</cfg>

		<profile name="beta">
			<cfg key="Version">1.0.beta</cfg>
			<cfg key="Description">from_xml_content</cfg>
		</profile>
	</project>
</config>
```

# Define Enter

Take the XML format `config` as an example, by adding the `cfg` tag under the `config.project` tag to set **run enter**

```xml
<cfg namespace="Config.Main.Job" key="Path">/test</cfg>
<cfg namespace="Config.Main.Job" key="Name">TestRun</cfg>
```

Define multiple **run entries** for use with *environment configuration (profile)*

```xml
<profile name="job_enter_1">
  <cfg namespace="Config.Main.Job" key="Path">/test</cfg>
  <cfg namespace="Config.Main.Job" key="Name">job1</cfg>
</profile>

<profile name="job_enter_2">
  <cfg namespace="Config.Main.Job" key="Path">/test</cfg>
  <cfg namespace="Config.Main.Job" key="Name">job2</cfg>
</profile>
```

Define a transformation **run enter**, use the non-existent job name `NONE` to activate the `Config.Main.Transformation.Name` variable

```xml
<profile name="ktr_enter">
  <cfg namespace="Config.Main.Job" key="Path">/test</cfg>
  <cfg namespace="Config.Main.Job" key="Name">NONE</cfg>
  <cfg namespace="Config.Main.Transformation" key="Name">transformation1</cfg>
</profile>
```

# Enter Run

To make the defined enter run, you need to use the `flow.UseProfileConfigRun` script. To run the script, add the *environment configuration (profile)* position parameter.

Combine the `config` in the above example as follows:

```xml
<config>
	<project name="default">
		<cfg key="Name">PDI project:default(use xml in rep dir)</cfg>
		<cfg key="Repository">default</cfg>
		<cfg key="Version">1.0test</cfg>
		<cfg key="Url">unknown</cfg>
		<cfg key="ExitFlag">false</cfg>
		<cfg key="DebugMode">true</cfg>
		<cfg key="UseStatus">true</cfg>
		<cfg namespace="Config.Time" key="StartTime">2000-01-01</cfg>
		<cfg namespace="Config.Time" key="EndTime">3000-01-01</cfg>
		
		<cfg namespace="Config.Main.Job" key="Path">/test</cfg>
		<cfg namespace="Config.Main.Job" key="Name">TestRun</cfg>

		<profile name="job_enter_1">
			<cfg namespace="Config.Main.Job" key="Path">/test</cfg>
			<cfg namespace="Config.Main.Job" key="Name">job1</cfg>
		</profile>

		<profile name="job_enter_2">
			<cfg namespace="Config.Main.Job" key="Path">/test</cfg>
			<cfg namespace="Config.Main.Job" key="Name">job2</cfg>
		</profile>

    <profile name="ktr_enter">
			<cfg namespace="Config.Main.Job" key="Path">/test</cfg>
			<cfg namespace="Config.Main.Job" key="Name">NONE</cfg>
			<cfg namespace="Config.Main.Transformation" key="Name">transformation1</cfg>
		</profile>
	</project>
</config>
```

Take `/test/TestRun` as the enter

```bash
sh flow.UseProfileConfigRun.sh
```

Take `/test/job1` as the enter

```bash
sh flow.UseProfileConfigRun.sh job_enter_1
```

Take `/test/job2` as the enter

```bash
sh flow.UseProfileConfigRun.sh job_enter_2
```

Take `/test/transformation1` as the enter

```bash
sh flow.UseProfileConfigRun.sh ktr_enter
```

# Job scheduling

Although the kettle itself has timing job steps to achieve simple timing, 
it is recommended to use the `jenkinsfile` and `jenkins` to define the job schedule. Jenkins can act as a cluster scheduler and is very complete.

In the KPT project, there are two Jenkins-related directories `jenkins/` and `.jenkins/`. The former is used to automate CI & CD, and the latter is used to define job schedules. Here we mainly explain the job scheduling directory `.jenkins/`.

In the above chapter, it is mentioned that KPT is run through a script. Take the `flow.UseProfileConfigRun` script as an example. By passing it *environment configuration (profile)* location parameters, run the transformation or job. So just write a `jenkinsfile` to run a local script, and set the timing expression (cron) to complete the scheduling.

For example: a `jenkinsfile` that contains a timing expression (cron) and uses the `flow.UseProfileConfigRun` script to activate `ktr_enter` *Environment configuration (profile)* Run the enter of `/test/transformation1`

```groovy
pipeline {
    agent any
    triggers {
        cron('H H * * *')
    }
    stages {
        stage('Build') {
            steps {
                script {
                    if (isUnix()) {
                        sh """
                        bash "flow.UseProfileConfigRun.sh" "ktr_enter" <&-
                        """
                    } else {
                        bat """
                        @echo off
                        call flow.UseProfileConfigRun.bat "ktr_enter"
                        """
                    }
                }
            }
        }
    }
}
```

In the example, (agent) defines the location to run, (triggers) defines when to run, and (stages) defines what to run. 
There is no directory location and log level involved in this example. 
It is already a bit cumbersome. so the simplified way is to use the `jenkins` job build , the scheduling directory `.jenkins/` directory already contains the `Project_Run-Profile.jenkinsfile` call the general `jenkins` job of the KPT enter, write A call to a general job will simplify the code.

For example: the above `jenkinsfile` and `Project_Run-Profile.jenkinsfile` are simplified to

```groovy
pipeline {
    agent { 
        label 'master'
    }
    options {
        disableConcurrentBuilds()
        disableResume()
    }
    triggers {
        cron('H H * * *')
    }
    stages {
        stage('Build') {
            steps {
                build job: 'Project_Run-Profile', parameters: [
                    [$class: 'StringParameterValue', 
                    name: 'Profile', 
                    value: 'ktr_enter']
                ]
            }
        }
    }
}
```

The CI & CD scripts in the KPT project already support automatic execution during deployment. Add the `jenkinsfile` script in the `.jenkins/` directory to jenkins, and you only need to deploy the seed `jenkinsfile` in `jenkins/` directory.