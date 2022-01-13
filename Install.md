## Install *it's frame*
### Add deps to *composer.json*
```json
{
    "name": "my web-app",
    "minimum-stability": "dev",

    "repositories": [
        {
            "type":"git",
            "url":"https://github.com/TsSaltan/its-php"
        }
    ],

    "require": {
        "php": ">=7.1",
        "tssaltan/its-php": "dev-1.0-dev"
    }
}
```

### Update composer dependencies 
`composer update`

### Add rules to *.htaccess*
```htaccess
AddDefaultCharset UTF-8

<FilesMatch "(.json)$">
    Require all denied
</FilesMatch>

RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d 
RewriteRule .* index.php [L]
```

### Include framework into *index.php* file
```php
include "./vendor/autoload.php"; // include composer autoloader

itsFrame::launch(
    [
        'root' => __DIR__, // application root dir (current dir)
        'plugins' => __DIR__ . DS . 'app' // directory for plugins
    ], 
    'its-testing/' // (optional) URI path to directory with application
);
```

### Example for *.gitignore* 
```
# Ignore all framework files
/~dir/*.*
/~dir/storage/*
/~dir/ts-framework/*
/~dir/ts-plugins/*
/~dir/ts-template/*
/~dir/vendor/*

# Instead of your project files 
!/~dir/composer.json
!/~dir/ts-plugins/my-plugin-name/
```