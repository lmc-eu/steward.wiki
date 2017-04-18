Test dependencies is basically something you want to avoid - it for example violates the [FIRST](https://pragprog.com/magazines/2012-01/unit-tests-are-first) principle and also limit possibility of parallelization.

However, there are certain scenarios in end-to-end tests, when dependency between two tests  (or two phases of one tests) may actually occur. For example:
- You add some item into database, and it takes some time until it is indexed by your fulltext engine, so you can verify the newly added item could be found through the search
- Your app sends an e-mail (eg. with password reset link) and you want to check this email on IMAP server to verify the reset link works as intended
- Seeding test fixtures (base data) for your functional tests is time/resources consuming, so you eg. create one user on beginning of your test suite and reuse this user in all other tests requiring an user data.

If the dependency is just because of order of the tests and limited to on test-case class, you can use PHPUnit's [`@depends`](https://phpunit.de/manual/current/en/writing-tests-for-phpunit.html#writing-tests-for-phpunit.test-dependencies) annotation.

If not, and you either need to *wait some time before tests* or the *dependency involves more then one test-case*, Steward provides a simple way how to define the dependency - you just define these two annotations for the test-case class:
- `@delayAfter` - contains fully qualified name of the test-case it depend on, like `Foo\Bar\MyTest`
- `@delayMinutes` (float) - delay in minutes after which this test-case should be run after the test-case defined in `@delayAfter`; could be also `0` or floating value like `0.1` (= 6 seconds)

First test (to be run before the `SecondTest` test-case):
```php 
<?php

namespace My;

class FirstTest extends \Lmc\Steward\Test\AbstractTestCase
{
    public function testSomething()
    {
    ...
    }
}
```

`SecondTest` will be run only after FirstTest (successfully) finishes and after defined delay (1.5 minute) passes:

```php 
<?php

namespace My;

/**
 * @delayAfter My\FirstTest
 * @delayMinutes 1.5
 */
class SecondTest extends \Lmc\Steward\Test\AbstractTestCase
{
    public function testSomething()
    {
    ...
    }
}
```