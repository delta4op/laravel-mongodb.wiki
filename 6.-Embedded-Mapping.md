# Embed One
```php
<?php

use Delta4op\Mongo\Documents\Document;
use Delta4op\Mongo\Documents\EmbeddedDocument;
use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;

/** @ODM\Document */
class User extends Document
{
    // ...

    /** @ODM\EmbedOne(targetDocument=Address::class) */
    private $address;

    // ...
}


/** @ODM\EmbeddedDocument */
class Address extends EmbeddedDocument
{
    /** @ODM\Field(type="string") */
    private $street;
    
    // ...
}
```

# Embed Many
```php
<?php

use Delta4op\Mongo\Documents\Document;
use Delta4op\Mongo\Documents\EmbeddedDocument;
use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;
use Doctrine\Common\Collections\ArrayCollection;

/** @ODM\Document */
class User extends Document
{
    // ...

    /** @ODM\EmbedMany(targetDocument=Phonenumber::class) */
    private $phoneNumbers;

    // ...
    public function __construct()
    {
        $this->phoneNumbers = new ArrayCollection();
    }
}

/** @ODM\EmbeddedDocument */
class PhoneNumber extends EmbeddedDocument
{
    /** @Field(type="string") */
    private $number;

    // ...
}
```

# Mixing Document Types
If you want to store different types of embedded documents in the same field, you can simply omit the targetDocument option:
```php
<?php

use Delta4op\Mongo\Documents\Document;
use Delta4op\Mongo\Documents\EmbeddedDocument;
use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;
use Doctrine\Common\Collections\ArrayCollection;

/** @ODM\Document */
class User extends Document
{
    // ..

    /** @ODM\EmbedMany */
    private $tasks;

    // ...
    public function __construct()
    {
        $this->tasks = new ArrayCollection();
    }
}
```
Now the $tasks property can store any type of document! The class name will be automatically stored in a field named _doctrine_class_name within the embedded document. The field name can be customized with the discriminatorField option:
```php
<?php

use Delta4op\Mongo\Documents\Document;
use Delta4op\Mongo\Documents\EmbeddedDocument;
use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;
use Doctrine\Common\Collections\ArrayCollection;

/** @ODM\Document */
class User extends Document
{
    // ..

    /**
     * @ODM\EmbedMany(discriminatorField="type")
     */
    private $tasks;

    // ...
    public function __construct() 
    {
        $this->tasks = new ArrayCollection();
    }
}
```
You can also specify a discriminator map to avoid storing the FQCN in each embedded document:
```php
<?php

use Delta4op\Mongo\Documents\Document;
use Delta4op\Mongo\Documents\EmbeddedDocument;
use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;
use Doctrine\Common\Collections\ArrayCollection;

/** @ODM\Document */
class User extends Document
{
    // ..

    /**
     * @ODM\EmbedMany(
     *   discriminatorMap={
     *     "download"=DownloadTask::class,
     *     "build"=BuildTask::class
     *   }
     * )
     */
    private $tasks;

    // ...
    public function __construct()
    {
        $this->tasks = new ArrayCollection();
    }
}
```
If you have embedded documents without a discriminator value that need to be treated correctly you can optionally specify a default value for the discriminator:
```php
<?php

use Delta4op\Mongo\Documents\Document;
use Delta4op\Mongo\Documents\EmbeddedDocument;
use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;
use Doctrine\Common\Collections\ArrayCollection;

/** @ODM\Document */
class User
{
    // ..

    /**
     * @EmbedMany(
     *   discriminatorMap={
     *     "download"=DownloadTask::class,
     *     "build"=BuildTask::class
     *   },
     *   defaultDiscriminatorValue="download"
     * )
     */
    private $tasks = [];

    // ...
}
```