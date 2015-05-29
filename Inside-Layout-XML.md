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