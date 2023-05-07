## Install *it's frame*
### Add deps to *composer.json*
```json
{
    "minimum-stability": "dev",
    "repositories": [
        {
            "type":"git",
            "url":"https://github.com/TsSaltan/its-php"
        }
    ],
    "require": {
        "php": ">=7.1",
        "tssaltan/its-php": "dev-dev"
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

itsFrame::init([
    'root' => __DIR__, // application root dir (current dir)
    'plugins' => __DIR__ . DS . 'app' // directory for plugins
])
->addPlugin('index')
->start();
```

### Example for *.gitignore* 
```
# Ignore vendors
/vendor/*

# Ignore editors
/.idea/*
/.phpintel/*
```