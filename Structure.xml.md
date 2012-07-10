A structure.xml file contains the environment specific configuration values for a deployment.

It looks something like this:

```xml
<Structure xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
  <ClientCode>BUC</ClientCode>
  <Environment>LOC</Environment>
  <Properties>
    <Property name="ClientDomain">{{ ClientCode }}.{{ Environment }}.example.com</Property>
    <Property name="QueueAppServer">ToBeOverriddenAsEnv</Property>
    <Property name="DbEncoded">
      Not a real value
    </Property>
    <Property name="DbUser">
      SomeUserName
    </Property>
    <Property name="DbPassword">
      NotAPassword
    </Property>
    <Property name="IsSys">notSYS</Property>
  </Properties>
  <PropertyGroups>
    <PropertyGroup identity="myId">
      <Label>GDS</Label>
      <Properties>
        <Property name="IsSys">
          SYS
        </Property>
        <Property name="avalue">idvalue</Property>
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