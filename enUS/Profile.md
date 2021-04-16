# Profile

Just like maven's compile time (file type) profile and spring's runtime (configuration type) profile,
KPT provides both file type and configuration type profile

File type profile can replace files, configuration type profile can replace variable values

**For example:** Development environment, database link can be fixed, produce environment, database configuration may be dynamically changed by using variables


## Settings

In the KPT project you will find the following file structure:

```
├─.profile/                profile directory
│    ├─dev/                    dev profile directory
│    ├─prod/                   prod profile directory
│    └─.profile                profile file management list
└─config.xml               configuration file
```

The `.profile/` folder uses different sub directories to hold different file-type profiles according to different profiles.
Which files are managed by profile can be defined in `.profile/.profile` (so it is easy to delete files not needed by profile)

The `.profile/config.xml` file can be used to define the configuration profile through the tag `<config><project><profile name="?">`, you can check the KPT template project [default](https://github.com/xiaoyao9184/Kettle-Project-Toolbox/blob/master/default/config.xml) in the `beta` profile, after the `beta` profile is activated, you can use the `Version` `Description` variable in PDI


## Activate

Currently it can be activated in 2 ways

- Copy the `.profile/.profile` file and rename it to the desired active profile
- Pass the position parameter when calling the `flow.UseProfileConfigRun.bat`/`flow.UseProfileConfigRun.sh` script and activate the desired profile.

**For example:** `.profile/.profile` is copied to `.profile/prod.profile`, which means that the `prod` profile is activated

**For example:** Run `flow.UseProfileConfigRun.bat A` to activate the `A` profile


### Activate multiple

You only need to link multiple profile names through the `,` symbol.

**For example:** `.profile/.profile` is copied as `.profile/prod,A.profile`, that is, `prod` `A` profile is activated

**For example:** Run `flow.UseProfileConfigRun.bat prod,B` to activate `prod` `B` profile


### Hybrid activation

1. Activate the desired profile by renaming the `.profile/.profile` file
2. At the same time, pass the position parameter when calling the `flow.UseProfileConfigRun.bat`/`flow.UseProfileConfigRun.sh` script to activate the desired profile

**For example:** `.profile/prod,A.profile` `flow.UseProfileConfigRun.bat B,C` will activate `prod` `A` `B` `C` 4 profiles.