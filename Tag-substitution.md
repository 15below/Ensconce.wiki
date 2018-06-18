The basic idea
--------------

If you have a string which will change between environments, Ensconce can update it for you.

* In an xml file? Set up a [[Substitutions.xml]] file with the changes you need.
* In every .myFileExtension file in your source directory? Use the --treatAsTemplateFilter *.myFileExtension option.
* In paths and database connection strings? Ensconce does this by default.

If Ensconce knows that a string needs to be rendered, it will look for brace delimited tags (`{{ likeThis }}`) and attempt to substitute in values from the loaded data dictionary (see [[structure.xml]]). The underlying library used is [NDjango](http://ndjango.org/index.php?title=NDjango_Home), and Ensconce supports the use of all of the default filters and tags.

So, assume that you've got the follow environment variables set, and you load the example [[structure.xml]] file.

* env:\ClientCode = NUC
* env:\Environment = LOC
* env:\AnExtraValue = SomeThingElse

Straight Forward Examples
-------------------------

* `"{{ ClientCode }}-{{ Environment }}"` => `"NUC-LOC"` (notice environment ClientCode takes priority over the one from the structure.xml)
* `"Is this a Sys? {{ IsSys }}"` => `"Is this a Sys? notSYS"`

The Database Login Special Case
-------------------------------

Values from the DbLogins section of the structure.xml are available via a special syntax to allow grouping a database user, default database and password together.

* `"The config user connects to the {{ DbLogins.config.DefaultDb }} database"` => `"The config user connects to the master database"`
* `"Data Source={{ DbServer }};Initial Catalog={{ DbLogins.AUDIT.DefaultDb }};User Id={{ DbLogins.AUDIT.Username }};Password={{ DbLogins.AUDIT.Password }};"` => `"Data Source=DatabaseAddress;Initial Catalog=NUC-LOC-AUDIT;User Id=NUC-LOC-AUDIT;Password=AnotherNotAPassword;"` (This works because DbLogins will ignore "{{ ClientCode }}-{{ Environment }}-" on the front of a username when trying to locate them in the structure file)
* `"{{ DbLogins.AUDIT.ConnectionString }}"` => `"Data Source=DatabaseAddress;Initial Catalog=NUC-LOC-AUDIT;User Id=NUC-LOC-AUDIT;Password=AnotherNotAPassword;"` (The ConnectionString option will only work if manually set, or the DbServer property is populated. Form if auto generated is as above, with Data Source set to the value of DbServer)

The Specific Instance Special Case
----------------------------------

If the environment variable `InstanceName` is set, values given in the structure.xml file in a property group with an identity attribute that matches will take precedence over other variables of the same name. Assuming env:\InstanceName = "myId":

* `"Is this a Sys for {{ InstanceName }}? {{ IsSys }}"` => `"Is this a Sys for myId? SYS"`

Playing with Django
-------------------

Django filters and blocks are allowed:

* `"{% if Value == "One" %}Boo!{% endif %}"` => `"Boo!"`
* `"{% if Value == "Two" %}Boo!{% endif %}"` => `""`
* `"{% if Value == "Two" %}Boo!{% else %}Raarr!{% endif %}"` => `"Raaarr!"`
* `"{% if Value == "One" && AnotherValue == "A" %}Raaarr!{% endif %}"` => `"Raaarr!"`
* `"{% if Value == "One" %}Boo!{% elif AnotherValue == "A" %}Raaarr!{% endif %}"` => `"Boo!"`
* `"{% if Value == "Two" %}Boo!{% elif AnotherValue == "A" %}Raaarr!{% endif %}"` => `"Raaarr!"`
* `"{{ Value|lower }}"` => `"one"`
* `"{{ NonExistantValue|exists }}"` => `"False"`
* `"{{ NonExistantValue|empty }}"` => `"True"`
* `"{{ NonExistantValue|default:'Three' }}"` => `"Three"`
* `"{{ NonExistantValue|default:'Three'|lower }}"` => `"three"`
* `"{{ Url|startsWith:'http://' }}"` => `"True"`
* `"{{ FilePath|endsWith:'.xml' }}"` => `"True"`
* `"{{ FilePath|contains:'name' }}"` => `"True"`
* `"{{ EncryptedValue|decrypt:'MyCertificate' }}"` => `"secret-password"`

Looping Over Multiple Instances
-------------------------------

Sometimes an application or service will need to know information about all of the other applications of a certain type. This is where labels on property groups come in. Each label on a property group creates a list of 'instances' that can be looped over:

* `"{% for instance in GDS %}{{ instance.identity }}+{{ instance.avalue }};{% endfor %}"` => `"myId+idvalue;myOtherId+idvalue2;"`

Does that all make sense? Well done - time to move onto the example use cases...

Valid Template Tags
-------------------

The version of ndajngo was a port of version 1.8 of django.
The docs for django can be found here: https://docs.djangoproject.com/en/1.8/ref/templates/builtins/#built-in-template-tags-and-filters