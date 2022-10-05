This chapter explains the basic mapping of objects and properties. Mapping of references and embedded documents will be covered in the next chapter Reference Mapping.

# Persistent Classes

In order to mark a class for object-relational persistence it needs to be designated as a document. This can be done through the @Document marker annotation.
```php
<?php

namespace Documents;

/** @Document */
class User
{
}
```

By default, the document will be persisted to a database named doctrine and a collection with the same name as the class name. In order to change that, you can use the db and collection option as follows:
```php
<?php

namespace Documents;

/** @Document(db="my_db", collection="users") */
class User
{
}
```

# Mapping Types
Here is a quick overview of the built-in mapping types:
- bin
- bin_bytearray
- bin_custom
- bin_func
- bin_md5
- bin_uuid
- bool
- collection
- custom_id
- date
- date_immutable
- decimal128
- file
- float
- hash
- id
- int
- key
- object_id
- raw
- string
- timestamp
You can read more about the available MongoDB types on [php.net](https://www.php.net/manual/en/book.bson.php).

Generally, the name of each built-in mapping type hints as to how the value will be converted. This list explains some of the less obvious mapping types:

- bin: string to MongoDB\BSON\Binary instance with a "generic" type (default)
- bin_bytearray: string to MongoDB\BSON\Binary instance with a "byte array" type
- bin_custom: string to MongoDB\BSON\Binary instance with a "custom" type
- bin_func: string to MongoDB\BSON\Binary instance with a "function" type
- bin_md5: string to MongoDB\BSON\Binary instance with a "md5" type
- bin_uuid: string to MongoDB\BSON\Binary instance with a "uuid" type
- collection: numerically indexed array to MongoDB array
- date: DateTime to MongoDB\BSON\UTCDateTime
- date_immutable: DateTimeImmutable to MongoDB\BSON\UTCDateTime
- decimal128: string to MongoDB\BSON\Decimal128, requires ext-bcmath
- hash: associative array to MongoDB object
- id: string to ObjectId by default, but other formats are possible
- timestamp: string to MongoDB\BSON\Timestamp
- raw: any type

# Property Mapping
After a class has been marked as a document it can specify mappings for its instance fields. Here we will only look at simple fields that hold scalar values like strings, numbers, etc. References to other objects and embedded objects are covered in the chapter Reference Mapping.

## Identifiers
Every document class needs an identifier. You designate the field that serves as the identifier with the @Id marker annotation. Here is an example:
```php
<?php

namespace Documents;

/** @Document */
class User
{
    /** @Id */
    private $id;
}
```
You can configure custom ID strategies if you don't want to use the default object ID. The available strategies are:

AUTO - Uses the native generated ObjectId.  
ALNUM - Generates an alpha-numeric string (based on an incrementing value).  
CUSTOM - Defers generation to a AbstractIdGenerator implementation specified in the class option.  
INCREMENT - Uses another collection to auto increment an integer identifier.  
UUID - Generates a UUID identifier.  
NONE - Do not generate any identifier. ID must be manually set.  
Here is an example how to manually set a string identifier for your documents:  
```php
<?php

/** Document */
class MyPersistentClass
{
    /** @Id(strategy="NONE", type="string") */
    private $id;

    public function setId(string $id): void
    {
        $this->id = $id;
    }

    //...
}
```
When using the NONE strategy you will have to explicitly set an id before persisting the document:
```php
<?php

//...

$document = new MyPersistentClass();
$document->setId('my_unique_identifier');
$dm->persist($document);
$dm->flush();
```
Now you can retrieve the document later:
```php
<?php

//...

$document = $dm->find(MyPersistentClass::class, 'my_unique_identifier');
```
You can define your own ID generator by extending the Doctrine\ODM\MongoDB\Id\AbstractIdGenerator class and specifying the class as an option for the CUSTOM strategy:
```php
<?php

/** Document */
class MyPersistentClass
{
    /** @Id(strategy="CUSTOM", type="string", options={"class"="Vendor\Specific\Generator"}) */
    private $id;

    public function setId(string $id): void
    {
        $this->id = $id;
    }

    //...
}
```

## Fields
To mark a property for document persistence the @Field docblock annotation can be used. This annotation usually requires at least 1 attribute to be set, the type. The type attribute specifies the Doctrine Mapping Type to use for the field. If the type is not specified, 'string' is used as the default mapping type since it is the most flexible.

Example:

```php
<?php

namespace Documents;

/** @Document */
class User
{
    // ...

    /** @Field(type="string") */
    private $username;
}
```