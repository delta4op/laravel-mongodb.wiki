# Overview

This library uses an [odm](https://www.doctrine-project.org/projects/doctrine-mongodb-odm/en/2.3/index.html) (object document mapper ) provided doctrine under the hood. 

One class should represent a **Document** or **EmbeddedDocument** of your mongodb bson object. All we need to do is provide ODM with some mapping information so that it knows how to consume the objects and persist them to the database. Thus mapping information is provided with Docblock Annotations in the php class.

**QueryBuilder** and **Repositories** are used to fetch documents from database. Then ODM converts the bson documents into php classes based on the mapping information provided in these classes. Then **DocumentManager** is used to save/update the documents in mongodb. 

# Documents & EmbeddedDocuments
Following is a bson document from our mongodb database
```son
{
  "_id": ObjectId('asdfasdasfasdasdsad'),
  "firstName": "John",
   "lastName": "Snow"
  "address": {
      "line1": "line1",
      "city": "Ahmedabad",
      "state": "Gujarat",
      "country": "India"
   },
  "hobbies": ["Football", "Gaming"],
  "accounts": [
      {"id": "A1","name": "FOO"},
      {"id": "A2","name": "BAR"}
   ]
}
```

Below is how the document and embedded document will look like
```php
namespace App\Mongo\Documents;

use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;
use Delta4op\Mongodb\Documents\Document;
use Doctrine\Common\Collections\ArrayCollection;

/**
 * @ODM\Document(
 *     collection="users",
 *     repositoryClass=App\Mongo\Repositories\UserRepository::class
 * )
 * @ODM\HasLifecycleCallbacks
 */
class User extends Document {

    /**
     * @var int
     * @ODM\Id
     */
    private $id;

   /**
     * @var string
     * @ODM\Field(type="string")
     */
    private $firstName;

   /**
     * @var string
     * @ODM\Field(type="string")
     */
    private $lastName;

   /**
     * @var string
     * @ODM\EmbedOne(targetClass=App\Mongo\Documents\Address::class)
     */
    private $address;

   /**
     * @var string[]
     * @ODM\Field(type="collection")
     */
    private $hobbies;

   /**
     * @var ArrayCollection & Account[]
     * @ODM\EmbedMany(targetClass=App\Mongo\Documents\Account::class)
     */
    private $accounts;

    public function __construct()
    {
        $this->accounts = new ArrayCollection;
    }

    public function getId(): string
    {
        return $this->id;
    }

    public function getFirstName(): ?string
    {
        return $this->firstName;
    }

    public function setFirstName(string $value): User
    {
       $this->firstName = $value;
       return $this;
    }

    public function getLastName(): ?string
    {
        return $this->lastName;
    }

    public function setLastName(string $value): User
    {
       $this->lastName = $value;
       return $this;
    }

    public function getHobbies(): array
    {
        return $this->hobbies;
    }

    public function setHobbies(array $values): User
    {
       $this->hobbies = $values;
       return $this;
    }

    public function setFirstName(Address $value): User
    {
       $this->address = $value;
       return $this;
    }

    public function getAddress(): Address|null
    {
        return $this->address;
    }

    public function setAccounts(ArrayCollection $accounts): User
    {
       $this->accounts = $accounts;
       return $this;
    }

    public function addAccount(Account $account): User
    {
       $this->accounts->add($account);
       return $this;
    }

    public function getAccounts(): ArrayCollection
    {
        return $this->accounts;
    }
}

/**
 * @ODM\EmbededDocument
 */
class Address extends EmbeddedDocument {
    /**
     * @var ?string
     * @ODM\Field(type="string")
     */
    private $line1;

   /**
     * @var ?string
     * @ODM\Field(type="string")
     */
    private $city;

   /**
     * @var ?string
     * @ODM\Field(type="string")
     */
    private $state;

   /**
     * @var ?string
     * @ODM\Field(type="string")
     */
    private $country;

    public function getLine1(): ?string
    {
        return $this->line1;
    }

    public function setLine1(string $value): User
    {
       $this->line1 = $value;
       return $this;
    }

    public function getCity(): ?string
    {
        return $this->city;
    }

    public function setCity(string $value): Address
    {
       $this->city = $value;
       return $this;
    }

    public function getState(): ?string
    {
        return $this->state;
    }

    public function setState(string $value): Address
    {
       $this->state = $value;
       return $this;
    }

    public function getCountry(): ?string
    {
        return $this->country;
    }

    public function setCountry(string $value): Address
    {
       $this->country = $value;
       return $this;
    }
}
```

# Saving Documents
This library provides a Document Manager `Delta4op\Mongodb\Managers` which is used to save/update documents

** example:**
```php
$user = (new User)
         ->setFirstName("foo")
         ->setLastName("foo");

$dm = Mongodb::manager();
$dm->persist($user);
$dm->flush();
```

# Querying documents
Repository and query builders are used to fetch documents

**example: repository**
```php
$repository = User::repository();

$repository->findAll();

$repository->find(3142);

$repository->findBy([
   'status' => 'ACTIVE'
]);

$repository->findBy([
   'status' => 'ACTIVE'
]);
```

**example: query builder**
```php
$qb = User::queryBuilder();

$qb->getQuery()->execute(); // returns cursor
$qb->getQuery()->execute()->toArray(); // returns array

$qb->field('status')->equals('ACTIVE')->getQuery()->execute();

$qb->field('status')->equals('ACTIVE')->limit(10)->skip(20)->getQuery()->toArray();
```
