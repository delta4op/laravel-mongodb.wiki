You can create your own custom mapping type. Custom mapping class needs to extend Doctrine\ODM\MongoDB\Types\Type and should be registered in mongodb config file. Below is the demonstration.

```php
<?php

namespace Delta4op\Mongodb\Types;

use Doctrine\ODM\MongoDB\Types\ClosureToPHP;
use Doctrine\ODM\MongoDB\Types\Type;
use Illuminate\Support\Carbon;
use MongoDB\BSON\UTCDateTime;

class CarbonDate extends Type
{
    use ClosureToPHP;

    public function convertToDatabaseValue($value): ?UTCDateTime
    {
        return isset($value) ? new UTCDateTime($value) : null;
    }

    /**
     * @param mixed $value
     * @return mixed
     */
    public function convertToPHPValue($value): mixed
    {
        if ($value === null) {
            return null;
        }

        if ($value instanceof UTCDateTime){
            return (new Carbon($value->toDateTime()));
        }

        return $value;
    }
}
```

define in `config/mongodb.php`
```php
<? php

return [
   // ...

  'types' => [
      'carbon' => App\Mongo\Types\CarbonType::class
  ]
]
```

now you can use it like below
```php
<?php

// ...

class User extends Document
{
    /** @Field(type="carbon") */
    private $createdAt;
}
```