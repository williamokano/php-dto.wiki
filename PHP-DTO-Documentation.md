# Docs
Hey guys, here it is the docs for this probl... project!

# How this DTO Works
This DTO aims to help you to manage your DTO's.

To create a DTO, just delete all your properties and add our trait to your class.

*Notice* that you don't need to add the interface, but if you need to check if the class implements the DTO's methods, just add the `implements IDto` to your classe so you don't need a lot of weird and conditionals to check if the DTO is implemented or not.

```php
use Katapoka\Katapoka\Dto;
use Katapoka\Katapoka\IDto;

class Test implements IDto {
    use Dto;
}

$test = new Test();
$test->firstName = 'William';
$test->lastName = 'Okano';

print_r($test->getProperties());
print_r($test->getChangedProperties());

$test->cleanAll();
print_r($test->getProperties());
print_r($test->getChangedProperties());
```