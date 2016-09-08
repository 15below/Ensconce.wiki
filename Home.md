Ensconce User Guide
===================

The basics
----------

Ensconce can be run in one of two ways: directly as a command line executable, and via a Powershell helper function included in deployHelp.ps1

At 15below we generally use the second method, partly because the deployment of many components require operations outside of Ensconce's remit (setting up IIS websites, etc) and partly because we use [Octopus Deploy](http://octopusdeploy.com) as our transfer mechanism to the server - and by default it runs deploy.ps1 on arrival. This is also why Ensconce comes packaged with a deploy.ps1 script itself.

Running Ensconce --help via either method gets you the following:

```
Configuration update console wrapper. See https://github.com/15below/Ensconce for details.
  -i, --stdin                Read template string from StdIn
  -h, --help                 Show this message and exit
  -w, --webservice=VALUE
                             NOTE! Ignored if env:/FixedStructure is true. Url
                               of webservice to retrieve a structure.xml file
                               from (can be tagged with environment variables,
                               default="{{ DeployService }}{{ ClientCode }}/{{
                               Environment }}")
      --fixedPath=VALUE      NOTE! Ignored if env:/FixedStructure is false.
                               Override path to structure.xml relative to
                               executable (default="structure.xml")
  -s, --substitutionPath=VALUE
                             Path to substition file, relative to executable. (
                               default="substitutions.xml")
  -x, --finalisePath         NOTE! Will ignore all other options except
                               webservice
      --scanDirForChanges=VALUE
                             Scan a directory for any un-finalised changes in
                               the directory hierarchy. If changes are detected,
                                Ensconce will return an error code.
  -d, --databaseName=VALUE   The name of the database to be deployed, assumes
                               that the process is running on the destination
                               server. Requires the deployFrom option. Can
                               optionally provide the databaseRepository option.
      --connectionString=VALUE
                             The connection string for the database to be
                               deployed, Requires the deployFrom option. Can
                               optionally provide the databaseRepository option.
      --databaseRepository=VALUE
                             The entry to be made in the repository field in
                               the RoundhousE version table. If not provided
                               defaults to an empty string. NOTE! Ignored if
                               databaseName is not provided.
  --roundhouseOutputPath=VALUE
                             Specify a directory for RoundhousE to store SQL files. Defaults to E:\RH\
  -t, --deployTo=VALUE       Path to deploy to. Required for the finalisePath
                               and copyToPath options, multiple values can be
                               specified.
  -f, --deployFrom=VALUE     Path to deploy from. Required for the copyTo and
                               databaseName options
  -c, --copyTo               Add the contents of the deployFrom directory to
                               the deployTo directories, replacing files with
                               the same name
  -r, --replace              Replace the current contents of the deployTo
                               directories
  -u, --updateConfig         Update config
  -q, --quiet                Turn off logging output (default=False, but always
                               True if -i set)
      --treatAsTemplateFilter=VALUE
                             File filter for files in the deploy from directory
                               to treat as templates. These will be updated
                               after config and before deployment.
```

A lot of Ensconce revolves around substituting environment specific variables into paths, config files, configuration strings and pretty much everywhere else you can think of. So before you go any further it's worth understanding both:

* [[structure.xml]] files (where the environment configuration comes from)
* [[Tag substitution]]

After that there are some common usage scenarios in the side bar to get you started.