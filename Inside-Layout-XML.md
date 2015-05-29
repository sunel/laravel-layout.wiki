#### Block

A basic layout block looks like
```xml
<block class="\Layout\Page\Html\TopMenu" name="topnav" template="render::template.page.html.topmenu">
</block>
```
Here
 
1. class = Php file where all functions used in ```render::template.page.html.topmenu``` are location. This the block class. For eg. In the current case it is ```\Layout\Page\Html\TopMenu```.
All the block class must be a instance of ```\Layout\Block```

2. name = any unique name given for the block 
3. template = path of the view file used

In the template file, we using various php function ```$_this``` object.  The ```$_this``` object is basically the object of the block type we defined. To see the significance of block type , open the file ```/path/to/project/vendor/sunel/laravel-layout/views/template/page/html/topmenu.blade.php``` There you will find a code.
```php

{? $items = $_this->getMenus() ?}

```

So the function ```$_this->getMenus()``` is a class function, which is defined in class ```\Layout\Page\Html\TopMenu```. So if block type is wrong, then a block doesn’t work.

