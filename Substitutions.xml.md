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
          <!-- Amends the 'Environment' appSetting value with the following value: -->
          <XPath>/configuration/appSettings/add[@key="Environment"]</XPath>
          <ChangeAttribute attributeName="value">{{ Environment|lower }}</ChangeAttribute>
        </Change>

        <Change>
          <!-- You can make multiple changes for a node: -->
          <XPath>/configuration/FifteenBelow.Config/application</XPath>
          <AddAttribute attributeName="name">DF</AddAttribute>
          <ChangeAttribute attributeName="name">My Service {{ InstanceName|default:'DF' }}</ChangeAttribute>
          <ChangeAttribute attributeName="shortName">MYSVC-{{ InstanceName|default:'DF' }}</ChangeAttribute>
          <ChangeAttribute attributeName="emailFromAddress">myservice-{{ ClientCode }}-{{ Environment }}-system@15below.com</ChangeAttribute>
        </Change>

        <Change>
           <!-- Replaces the connectionStrings node with the following contents: -->
          <XPath>/configuration/connectionStrings</XPath>
          <ReplacementContent><![CDATA[
            <add name="auditing" connectionString="{{ DbLogins.Auditing.ConnectionString }}" />
            <add name="datastore" connectionString="{{ DbLogins.DataStore.ConnectionString }}" />
          ]]></ReplacementContent>
        </Change>

        <Change>
          <!-- Adds an additional node to the connectionStrings node with the following content: -->
          <XPath>/configuration/connectionStrings</XPath>
          <AddChildContent><![CDATA[
            <add name="events" connectionString="{{ DbLogins.Events.ConnectionString }}" />
          ]]></AddChildContent>
        </Change>

        <Change>
          <!-- Adds an additional node to the connectionStrings node, if the node doesn't exist, with the following content: -->
          <XPath>/configuration/connectionStrings</XPath>
          <AddChildContent ifNotExists="/configuration/connectionStrings/add[@name='events']"><![CDATA[
            <add name="events" connectionString="{{ DbLogins.Events.ConnectionString }}" />
          ]]></AddChildContent>
        </Change>

        <Change>
          <!-- Adds an additional node after the given node, as a sibling, with the following content: -->
          <XPath>/configuration/FifteenBelow.Config/application/categories/category[@name='test']</XPath>
          <AppendAfter><![CDATA[
            <category name='test-sibling'>
              <items>
                <item name='test-setting' value='test' />
              </items>
            </category>
          ]]></AppendAfter>
        </Change>

        <Change>
          <!-- Remove a node's attributes: -->
          <XPath>configuration/FifteenBelow.Config/application</XPath>
          <RemoveCurrentAttributes />
        </Change>

        <!-- New syntax as of Ensconce 1.1.0: -->

        <Change type="AddChildContent" xPath="/root" ifNotExists="/root/testing">
          <!-- Adds a testing node to the root node if it doesn't exist: -->
          <Content>
            <![CDATA[<testing/>]]>
          </Content>
        </Change>

        <Change type="ReplacementContent" xPath="/root/testing">
          <!-- Replaces the contents of the testing node: -->
          <Content>
            <![CDATA[<test myAttr="before">value</test>]]>
          </Content>
        </Change>

        <Change type="RemoveCurrentAttributes" xPath="/root/testing/test" />

        <Change type="ChangeAttribute" xPath="/root/testing/test" attributeName="myAttr2" value="after"/>

        <Change type="AppendAfter" xPath="/root/testing/test">
          <Content>
            <![CDATA[<test myAttr="new">new-value</test>]]>
          </Content>
        </Change>
        
        <Change type="AddAttribute" xPath="/root/testing/test[2]" attributeName="myNewAttr" value="new-attribute"/>

        <Change type="ChangeAttribute" xPath="/root/testing/test[2]" attributeName="myNewAttr" value="updated-attribute"/>

        <Change type="ChangeValue" xPath="/root/testing" value="new-value"/>

        <!-- Conditional change using the new 'if' attribute: -->
        <Change type="ChangeAttribute" xPath="/root/value" attributeName="myAttr" value="after" if="Environment == 'INT'" />

      </Changes>
    </File>

    <File Filename="D:\Services\MyService\Path.to.another.config">
      <!-- Replace the entire contents with the contents of another file -->
      <ReplacementTemplate>D:\Services\MyService\Path.to.a.template.config</ReplacementTemplate>
    </File>

    <File Filename="D:\Services\MyService\Path.to.a.json.file.json">
      <Change type="ChangeValue" jsonPath="$.AppSettings.Environment" value="{{ Environment }}" />
    </File>   

  </Files>
</Root>
```
