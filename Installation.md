1. Extract release files to **protected/extensions/sitemapgenerator**. Expected directory structure: protected/extensions/sitemapgenerator/SitemapGenerator.php.

2. Configuration of **/protected/config/main.php**

``` php
<?php
return array(
        ...
        'controllerMap'=>array(
                'sitemap'=>array(
                        'class'=>'ext.sitemapgenerator.SGController',
                        'config'=>array(
                                'sitemap.xml'=>array(
                                        'aliases'=>array(
                                                'application.controllers',
                                        ),
                                ),
                        ),
                ),
        ),
        ...
        'components'=>array(
                'urlManager'=>array(
                        'rules'=>array(
                                array(
                                        'class'=>'ext.sitemapgenerator.SGUrlRule',
                                        'route'=>'/sitemap', // Optional. Default: '/sitemap'
                                        ),
                                
                        ),
                ),
        ),
);
```

That's all. Now you can add to your sitemap.xml file any URLs from '_application.controllers_' folder. File will be accessible by URL: http://yourhost/sitemap.xml

If you need more complex configuration or even index file for sitemaps, please see [Configuration](https://github.com/duncanmapes/yii-sitemapgenerator/wiki/Configuration) wiki page.