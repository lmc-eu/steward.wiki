You often don't want to run whole test suite - especially when debugging tests and running them locally.

There are several ways to define which tests you want to run by Steward.

## Run only one testcase class
Use `--pattern` option and specify whole file name:

```bash
vendor/bin/steward run staging chrome -vvv --pattern ProductDetailTest.php
```

## Run only one test method of one testcase class:
Combine `--pattern` with `--filter` to run only one method of one file:

```bash
vendor/bin/steward run staging chrome -vvv --pattern ProductDetailTest.php --filter shouldAddMultipleProductsToCart
```

## Run group of tests
This will run only testcase classes having `@group` annotation like this:

```php
/**
 * @group login
 * @group foo
 */
class LoginTest extends AbstractTestCase
{
...
}
```

```bash
vendor/bin/steward run staging chrome -vvv --group login
```
Multiple groups could be selected to be run:
```bash
vendor/bin/steward run staging chrome -vvv --group login --group checkout
```

## Exclude group of tests
You can use `--exclude-group` option to exclude specific group of tests:
```bash
vendor/bin/steward run staging chrome -vvv --exclude-group login
```

Also note `--exclude-group` and `--group` options could be combined:
```bash
vendor/bin/steward run staging chrome -vvv --group account --group checkout --exclude-group login
```