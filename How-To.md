### Add Css

This will add the css to all pages

```xml
<?xml version="1.0"?>
<layout>
    <default>
        <reference name="head">
            <action method="addCss">
                <stylesheet>path/to/style.css</stylesheet>
            </action>
        </reference>
    </default>
</layout>
```

This is will add the css to specific page with the given handler

```xml
<?xml version="1.0"?>
<layout>
    <[page handle]>
        <reference name="head">
            <action method="addCss">
                <stylesheet>path/to/style.css</stylesheet>
            </action>
        </reference>
    </[page handle]>
</layout>
```

**Options**

```xml
<action method="addCss">
  <stylesheet>path/to/style.css</stylesheet>
  <params>id="someid" foo="bar"</params>
  <if>lt IE 8</if>
</action>
```

#### Add External Css

```xml
<action method="addExternalItem">
  <type>external_css</type>
  <name>//maxcdn.bootstrapcdn.com/bootstrap/3.3.1/css/bootstrap.min.css</name>
  <params/>
</action>
```

#### Master Css 

Master Css is nothing but, you will have all the css combined and minified in to single file to reduce the number of resource request. So to support this we need to remove all the css previously added form any layout files and add this one  master file.

Not a big problem, we have a simple method to achieve this

```xml
<action method="addMasterCss">
  <stylesheet>path/to/master.css</stylesheet>
</action>
```
This is remove all the css that are added using ```addCss``` and add the master css.

### Remove Css
```xml
<reference name="head">
  <action method="removeItem">
     <type>css</type>
     <name>path/to/style.css</name>
  </action>
</reference>
```

### Add Javascript

This will add the Javascript to all pages

```xml
<?xml version="1.0"?>
<layout>
    <default>
        <reference name="head">
            <action method="addJs">
                <script>path/to/app.js</script>
            </action>
        </reference>
    </default>
</layout>
```

This is will add the Javascript to specific page with the given handler

```xml
<?xml version="1.0"?>
<layout>
    <[page handle]>
        <reference name="head">
            <action method="addJs">
                <script>path/to/app.js</script>
            </action>
        </reference>
    </[page handle]>
</layout>
```

**Options**

```xml
<action method="addJs">
  <stylesheet>path/to/app.js</stylesheet>
  <params>id="someid" foo="bar"</params>
  <if>lt IE 8</if>
</action>
```

#### Add External Css

```xml
<action method="addExternalItem">
  <type>external_js</type>
  <name>//maxcdn.bootstrapcdn.com/bootstrap/3.3.1/js/bootstrap.min.js</name>
  <params/>
</action>
```

#### Master JS

It is same as Master Js

```xml
<action method="addMasterJs">
   <script>path/to/master.js</script>
</action>
```
This is remove all the js that are added using ```addJs``` and add the master js.


### Remove Javascript
```xml
<reference name="head">
  <action method="removeItem">
    <type>js</type>
    <name>path/to/app.js</name>
  </action>
</reference>
```

### Add Child Block
...

### Call Child Block
...

### Unset Child Block
...

### Remove Child Block
...

### Add Menu
...

### Enable Cache
...

### Disable Cache
...

### Update Head Section
...

### Add Breadcrumbs
...

### Create Custom Skeleton
...
