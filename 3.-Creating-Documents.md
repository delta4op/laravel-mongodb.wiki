## Create document using command
```php
// creates a document App\Mongo\Documents\User.php
php artisan make:document User 

// creates an embedded document
php artisan make:document Address -e

// specify collection
php artisan make:document User -c=users
```

## Modify default documents folder
By default the documents get created under `App\Mongo\Documents` folder. You can change this by modifying the `mongodb.php` config file.
```php
'makeDocument' => [
    'directory' => base_path('app/Custom/Folder'),
],
```

## Base Document
A document class extends to `Delta4op\Mongodb\Documents\Document::class` and an embedded document extends to `Delta4op\Mongodb\Documents\EmbeddedDocument::class`.

In some cases you may want to have your own base document class and base embedded document class. 
`App\Mongo\Documents\BaseDocument.php`
```php
<?php

namespace App\Mongo\Documents;

use Delta4op\Mongodb\Documents\Document;

abstract class BaseDocument extends Document
{
    /**
     * Connection name
     *
     * @var null|string
     */
    const CONNECTION = 'db1';
}

```
`App\Mongo\Documents\BaseEmbeddedDocument.php`
```php
<?php

namespace App\Mongo\Documents;

use Delta4op\Mongodb\Documents\EmbeddedDocument;

abstract class BaseEmbeddedDocument extends EmbeddedDocument
{
    //
}
```
You can specify this in `config/mongodb.php` file like following
```php
'makeDocument' => [
    'directory' => base_path('app/Mongodb/Documents'),
    'baseDocument' => App\Mongodb\Documents\BaseDocument::class,
    'baseEmbeddedDocument' => App\Mongodb\Documents\BaseEmbeddedDocument::class,
],
```
now the `make:document` command will extend these documents