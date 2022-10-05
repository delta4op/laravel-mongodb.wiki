ODM currently offers two supported methods of inheritance: `single collection` and `collection per class`

# Mapped Superclass

A mapped superclass is an abstract or concrete class that provides mapping information for its subclasses, but is not itself a document. Typically, the purpose of such a mapped superclass is to define state and mapping information that is common to multiple document classes.

```php
/** @ODM\MappedSuperclass */
abstract class BaseDocument extends Document
{

}
```

# Single Collection Inheritance
In single collection inheritance, each document is stored in a single collection and a discriminator field is used to distinguish one document type from another.  

simple example
```php
<?php

namespace Documents;

/**
 * @ODM\Document
 * @ODM\InheritanceType("SINGLE_COLLECTION")
 * @ODM\DiscriminatorField("type")
 * @ODM\DiscriminatorMap({"person"=Person::class, "employee"=Employee::class})
 */
class Person
{
    // ...
}

/**
 * @ODM\Document
 */
class Employee extends Person
{
    // ...
}
```

The discriminator value allows Doctrine to infer the class name to instantiate when hydrating a document. If a discriminator map is used, the discriminator value will be used to look up the class name in the map.

Now, if we query for a Person and its discriminator value is employee, we would get an Employee instance back:
```
<?php

$dm = Mongodb::manager();
$employee = new Employee();
// ...
$dm->persist($employee);
$dm->flush();

$repository = Person::repository();
$employee = $repository->find(Person::class, $employee->getId()); // instanceof Employee
```

Even though we queried for a Person, odm will know to return an Employee instance because of the discriminator map!

If your document structure has changed and you've added discriminators after already having a bunch of documents, you can specify a default value for the discriminator field:
```php
/**
 * @ODM\Document
 * @ODM\InheritanceType("SINGLE_COLLECTION")
 * @ODM\DiscriminatorField("type")
 * @ODM\DiscriminatorMap({"person"=Person::class, "employee"=Employee::class})
 * @ODM\DefaultDiscriminatorValue("person")
 */
```

# Collection Per Class Inheritance
With collection per class inheritance, each document is stored in its own collection and contains all inherited fields:
```php
<?php

namespace Documents;

/**
 * @ODM\Document
 * @ODM\InheritanceType("COLLECTION_PER_CLASS")
 */
class Person
{
    // ...
}

/**
 * @ODM\Document
 */
class Employee extends Person
{
    // ...
}
```
A discriminator is not needed with this type of inheritance since the data is separated in different collections.