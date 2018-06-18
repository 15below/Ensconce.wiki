A Substitutions.xml file contains a set of transformations to apply to one or more xml/config files.

The file
========

It looks something like this:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Root xmlns="http://15below.com/Substitutions.xsd">
  <Namespaces />
  <Files>
    <File Filename="D:\Services\MyService\Path.to.your.exe.config">
      <Changes>
        <Change>
          <XPath>/configuration/appSettings/add[@key="Environment"]</XPath>
          <!-- Amends the 'Environment' appSetting value with the following value: -->
          <ChangeAttribute attributeName="value">{{ Environment|lower }}</ChangeAttribute>
        </Change>
        <Change>
          <XPath>/configuration/FifteenBelow.Config/application</XPath>
          <!-- You can make multiple changes for a node: -->
          <ChangeAttribute attributeName="name">My Service {{ InstanceName|default:'DF' }}</ChangeAttribute>
          <ChangeAttribute attributeName="shortName">MYSVC-{{ InstanceName|default:'DF' }}</ChangeAttribute>
          <ChangeAttribute attributeName="emailFromAddress">myservice-{{ ClientCode }}-{{ Environment }}-system@15below.com</ChangeAttribute>
        </Change>
        <Change>
          <XPath>/configuration/connectionStrings</XPath>
           <!-- Replaces the connectionStrings node with the following contents: -->
          <ReplacementContent><![CDATA[
            <add name="auditing" connectionString="{{ DbLogins.Auditing.ConnectionString }}" />
            <add name="datastore" connectionString="{{ DbLogins.DataStore.ConnectionString }}" />
          ]]></ReplacementContent>
        </Change>
        <Change>
          <XPath>/configuration/connectionStrings</XPath>
          <!-- Adds an additional node to the connectionStrings node with the following content: -->
          <AddChildContent><![CDATA[
            <add name="events" connectionString="{{ DbLogins.Events.ConnectionString }}" />
          ]]></AddChildContent>
        </Change>
        <Change>
          <XPath>/configuration/connectionStrings</XPath>
          <!-- Adds an additional node to the connectionStrings node, if the node doesn't exist, with the following content: -->
          <AddChildContent ifNotExists="/configuration/connectionStrings/add[@name='events']"><![CDATA[
            <add name="events" connectionString="{{ DbLogins.Events.ConnectionString }}" />
          ]]></AddChildContent>
        </Change>
        <Change>
          <XPath>/configuration/FifteenBelow.Config/application/categories/category[@name='test']</XPath>
          <!-- Adds an additional node after the given node, as a sibling, with the following content: -->
          <AppendAfter><![CDATA[
            <category name='test-sibling'>
              <items>
                <item name='test-setting' value='test' />
              </items>
            </category>
          ]]></AppendAfter>
        </Change>
        <Change>
          <XPath>configuration/FifteenBelow.Config/application</XPath>
          <!-- Remove a node's attributes: -->
          <RemoveCurrentAttributes />
        </Change>
      </Changes>
    </File>
    <File Filename="D:\Services\MyService\Path.to.another.config">
      <!-- Replace the entire contents with the contents of another file -->
      <ReplacementTemplate>D:\Services\MyService\Path.to.a.template.config</ReplacementTemplate>
    </File>
  </Files>
</Root>
```
