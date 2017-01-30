# Docs
Hey guys, here it is the docs for this probl... project!

# How this DTO Works
This DTO aims to help you to manage your DTO's.

To create a DTO, just delete all your properties and add our trait to your class.

*Notice* that you don't need to add the interface, but if you need to check if the class implements the DTO's methods, just add the `implements IDto` to your classe so you don't need to do a lot of weird stuff and conditionals to check if the DTO is implemented or not.

```php
use Katapoka\Katapoka\Dto;
use Katapoka\Katapoka\IDto;

class Test implements IDto {
    use Dto;
}

$test = new Test();
$test->firstName = 'William';
$test->lastName = 'Okano';
$test->age = 28;

print_r($test->getProperties()); // ['firstName' => 'William', 'lastName' => 'Okano', 'age' => 28]
print_r($test->getChangedProperties()); // ['firstName' => 'William', 'lastName' => 'Okano', 'age' => 28]

$test->cleanProperty('lastName');
print_r($test->getProperties()); // ['firstName' => 'William', 'lastName' => 'Okano', 'age' => 28]
print_r($test->getChangedProperties()); // ['firstName' => 'William', 'age' => 28]

$test->cleanAll();
print_r($test->getProperties()); // ['firstName' => 'William', 'lastName' => 'Okano', 'age' => 28]
print_r($test->getChangedProperties()); // []

unset($test->firstName);
print_r($test->getProperties()); // ['lastName' => 'Okano', 'age' => 28]

$test->delete('age');
print_r($test->getProperties()); // ['lastName' => 'Okano']
```

# Methods
## fill($data, $replace)
Set an array of new data to the DTO object. `$data` should be property => value If replace is set to `false`, it will merge the existing one with the new ones and if set to `false` it will replace.

## set($property, $value)
Set new data to the DTO object.