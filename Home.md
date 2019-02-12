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
      --fixedPath=VALUE      Override path to structure.xml relative to
                               executable (default="Env:\FixedPath")
  -s, --substitutionPath=VALUE
                             Path to substition file, relative to executable. (
                               default="substitutions.xml")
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
  -t, --deployTo=VALUE       Path to deploy to. Required for the copyTo &
                               replace option, multiple values can be specified.
  -f, --deployFrom=VALUE     Path to deploy from. Required for the copyTo &
                               replace and databaseName options
  -c, --copyTo               Add the contents of the deployFrom directory to
                               the deployTo directories, replacing files with
                               the same name
  -r, --replace              Replace the current contents of the deployTo
                               directories
  -u, --updateConfig         Update config
      --ofc, --outputFailureContext
                             Output Failure Context
  -q, --quiet                Turn off logging output (default=False, but always
                               True if -i set)
      --treatAsTemplateFilter=VALUE
                             File filter for files in the deploy from directory
                               to treat as templates. These will be updated
                               after config and before deployment.
      --warnOnOneTimeScriptChanges=VALUE
                             If one-time-scripts have had changes, only treat
                               them as warnings, not as errors. Defaults to
                               False.
      --withTransaction=VALUE
                             Execute RoundhousE in transactional mode. Defaults
                               to True.
      --roundhouseOutputPath=VALUE
                             Specify a directory for RoundhousE to store SQL
                               files. Defaults to E:\RH\
      --dropDatabase         Drop database, useful if you need to test
                               installations on a fresh database or need
                               control of databases for performance/load tests.
      --dropDatabaseConfirm  Drop database Confirmation, used to confirm that
                               database is to be dropped (for safety)
      --dr, --deployReports  Deploy Reporting service reports. See
                               reportVariable help for example usage.
      --drr, --deployReportingRole
                             Deploy Reporting service role for User. See
                               reportVariable help for example usage.
      --rsv, --reportVariable=VALUE
                             Deploy either reports (.rdl files) or add a role
                               to a local/domain user.

                               Both options requires Reporting Service
                               Variables (--rsv). multiple values can (and must)
                                be specified.

                               Example Usage:

                               # Deploy Reports
                                --dr
                                --rsv reportingServicesUrl=http://
                               reportingservices.yourserver.com:80/ReportServer_
                               INSTANCE/ReportService2010.asmx
                                --rsv networkDomain=DOMAIN
                                --rsv networkLogin=USER
                                --rsv networkPassword=PASSWORD

                                --rsv parentFolder=PARENT_FOLDER
                                --rsv subFolder=SUB_FOLDER
                                --rsv dataSourceName=DATA-SOURCE-NAME
                                --rsv dataSourceConnectionString=Data Source=(
                               local);Initial Catalog=DATABASE01
                                --rsv dataSourceUserName=DBUSER1
                                --rsv dataSourcePassword=DBPASSWORD1
                                --rsv reportSourceFolder=C:\TEMP\PATH_TO_
                               REPORTS\SUB_FOLDER

                               # Deploy Reporting Role for User
                                --drr
                                --rsv reportingServicesUrl=http://
                               reportingservices.yourserver.com:80/ReportServer_
                               INSTANCE/ReportService2010.asmx
                                --rsv networkDomain=DOMAIN
                                --rsv networkLogin=USER
                                --rsv networkPassword=PASSWORD

                                --rsv itemPath=/PARENT_FOLDER
                                --rsv reportingUserToAddRoleFor=DOMAIN\USER
                                --rsv reportingRoleToAdd="Content Manager"
      --dictionaryPostUrl=VALUE
                             Specify a url to post the tag directory to (as
                               JSON)
      --dictionarySavePath=VALUE
                             Specify a file to save the tag directory to (as
                               JSON)
      --backupSource=VALUE   Specify the source directory of the backup,
                               multiple values can be specified.  Required for
                               the backup option
      --backupDestination=VALUE
                             Specify the destination file for the backup.
                               Required for the backup option
      --bo, --backupOverwrite
                             Specify if the backup should overwrite an existing
                               file
```

A lot of Ensconce revolves around substituting environment specific variables into paths, config files, configuration strings and pretty much everywhere else you can think of. So before you go any further it's worth understanding both:

* [[Structure.xml]] files (where the environment configuration comes from)
* [[Tag substitution]]