A structure.xml file contains the environment specific configuration values for a deployment.

The file
========

It looks something like this:

```xml
<Structure xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
  <ClientCode>BUC</ClientCode>
  <Environment>LOC</Environment>
  <Properties>
    <Property name="ClientDomain">{{ ClientCode }}.{{ Environment }}.example.com</Property>
    <Property name="QueueAppServer">ToBeOverriddenAsEnv</Property>
    <Property name="DbServer">DatabaseAddress</Property>
    <Property name="DbEncoded">Not a real value</Property>
    <Property name="DbUser">SomeUserName</Property>
    <Property name="DbPassword">NotAPassword</Property>
    <Property name="IsSys">notSYS</Property>
  </Properties>
  <PropertyGroups>
    <PropertyGroup identity="myId">
      <Label>GDS</Label>
      <Properties>
        <Property name="IsSys">SYS</Property>
        <Property name="avalue">idvalue</Property>
      </Properties>
    </PropertyGroup>
    <PropertyGroup identity="myOtherId">
      <Label>GDS</Label>
      <Properties>
        <Property name="IsSys">SYS</Property>
        <Property name="avalue">idvalue2</Property>
      </Properties>
    </PropertyGroup>
  </PropertyGroups>
  <DbLogins>
    <DbLogin>
      <Name>config</Name>
      <DefaultDb>master</DefaultDb>
      <Password>NoPasswordsRoundHere</Password>
    </DbLogin>
    <DbLogin>
      <Name>{{ ClientCode }}-{{ Environment }}-AUDIT</Name>
      <DefaultDb>{{ ClientCode }}-{{ Environment }}-AUDIT</DefaultDb>
      <Password>AnotherNotAPassword</Password>
    </DbLogin>
  </DbLogins>
</Structure>
```

When Ensconce is run, it will attempt to load a set of structure data. By default it will try and hit a web service at:

`{{ DeployService }}{{ ClientCode }}/{{ Environment }}`

where values in brackets are substituted from environment variables with the same name.

For example, if you run Ensconce via Powershell like this:

```ps
. deployHelp.ps1 # Loads ensconce powershell helper method

Set-Content env:\DeployService http://deploy.internal.com/deployService/
Set-Content env:\Environment UAT
Set-Content env:\ClientCode CUST1

ensconce --updateConfig --deployFrom .
```

it will try and hit a webservice at http://deploy.internal.example.com/deployService/CUST1/UAT and use the xml it downloads from there to update the configuration of something in the current directory.

What Ensconce does with the data
================================

Ensconce builds a combined 'dictionary' of config values from environment variables and the structure.xml file which can then be used in substitutions. It evaluates them in this order:

* Environment variables
* ClientCode and Environment from the structure.xml file
* Other properties and database logins from the structure file

If multiple sources contain a variable with the same name, the first one loaded takes precedence: so if you have an environment variable called 'ClientCode' with a value of "CUST1" and a 'ClientCode' tag at the start of the structure file with value "CUST2", Ensconce will take the value of ClientCode as "CUST1". The only exception to this are instance specific variables, which can override an environment variable in the context of the specific instance. The `{{ ClientCode }}` and `{{ Environment }}` tags can be used in other properties, but *no other tags can be*.

The values in the dictionary can be accessed via [[Tag substitution]], and used in most places throughout Ensconce (including in most of Ensconce's command line parameters).