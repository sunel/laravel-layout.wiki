### Block

A basic layout block looks like
```xml
<block class="\Layout\Page\Html\TopMenu" name="topnav" template="render::template.page.html.topmenu">
</block>
```
Here
 
1. class = Php file where all functions used in ```render::template.page.html.topmenu``` are location. This the block class. For eg. In the current case it is ```\Layout\Page\Html\TopMenu```.
All the block class must be a instance of **```\Layout\Block```**

2. name = any unique name given for the block 
3. template = path of the view file used

In the template file, we using various php function ```$_this``` object.  The ```$_this``` object is basically the object of the block type we defined. To see the significance of block type , open the file ```/path/to/project/vendor/sunel/laravel-layout/views/template/page/html/topmenu.blade.php``` There you will find a code.
```php
{? $items = $_this->getMenus() ?}
```

So the function ```$_this->getMenus()``` is a class function, which is defined in class ```\Layout\Page\Html\TopMenu```. So if block type is wrong, then a block doesn’t work.

#### Child Block

Put one block tag inside another to make a child block.

```xml
 <block class="\Layout\Block" name="parent" as="parent" template="parent">
      <block class="\Layout\Block" name="child.1" as="child.1" template="child.1">
         <block class="\Layout\Block" name="child.1.1" as="child.1.1" template="child.1.1">
      </block>
      <block class="\Layout\Block" name="child.2" as="child.2" template="child.2">
 </block>
```

In the view file **parent.blade.php** you can access the child block by

```php
   {!! $_this->getChildHtml('child.1') !!}
   {!! $_this->getChildHtml('child.2') !!}
```

In the view file **child.1.blade.php** you can access the child block by

```php
   {!! $_this->getChildHtml('child.1.1') !!}
```

```$_this->getChildHtml()``` function, it is basically used to the get the content of the its child block. 

Making child blocks, divides your view logic into separate files, and make reading of code simpler.

### Default

```xml
  <default>
    ...
  </default>
```

The default tag means,  all blocks inside this tag are to be shown in all the pages. So blocks like header, footer, menu etc are placed inside tag, so that they are shown in all pages.

### Reference & Action

To Explain these node we will look into a scenario.

**The Root Block and Default Root Templates**

There are 5 different type of page structures. These are 
 - 1 column layout - [template/page/1column.blade.php][1]
 - 2 column left   - [template/page/2columns-left.blade.php][2]
 - 2 column right  - [template/page/2columns-right.blade.php][3]
 - 3 column layout - [template/page/3columns.blade.php][4]
 - empty layout    - [template/page/empty.blade.php][5]

In these files you will see HTML skeleton structure which has divided the page into header, footer, left column, right column, main body etc, these files make the basic skeleton of the pages. You will find many 

```php
   {!! $_this->getChildHtml() !!}
```
 function in these templates.

**default.xml** layout file, also contains an important block i.e the **root** block.  This block is defined inside the tag as

```xml
<block class="\Layout\Page\Html" name="root" output="toHtml" template="render::template.page.3columns">
  ...
</block>
```
The root block is like the top most parent block, this block defines the structure of a page and all other block comes as children of the root block.

[1]:https://github.com/sunel/laravel-layout/blob/develop/views/template/page/1column.blade.php
[2]:https://github.com/sunel/laravel-layout/blob/develop/views/template/page/2columns-left.blade.php
[3]:https://github.com/sunel/laravel-layout/blob/develop/views/template/page/2columns-right.blade.php
[4]:https://github.com/sunel/laravel-layout/blob/develop/views/template/page/3columns.blade.php
[5]:https://github.com/sunel/laravel-layout/blob/develop/views/template/page/empty.blade.php