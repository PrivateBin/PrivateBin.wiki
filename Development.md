This fork of the original PrivateBin of Sebsauvage was refactored into an object oriented MVC structure. The `index.php` only loads an autoloader (`lib/auto.php`) and starts the application by instancing a `privatebin` object.

## Code Style

To make it easy for you to adopt our code style, we provide you some configuration files for different tools. You just have to install the necessary tools in your IDE and they should use our configuration files automatically.

* Basic style: [editorconfig](http://editorconfig.org/)
* JavaScript: [ESLint](https://github.com/PrivateBin/PrivateBin/blob/master/.eslintrc)
* CSS: [CSSLint](https://github.com/CSSLint/csslint)

## Structure

The main code or **controller** is found in `lib/PrivateBin.php`.

The **data storage abstractions** are in the `lib/Data/` folder.

The **models** are in the `lib/Model/` folder.

The **view** is in `lib/View.php` and uses PHP template files located in the `tpl/` folder.

Any option that not every server administrator might want to use or provide should be implemented with **configuration** options in the file `cfg/conf.ini`, default settings are defined in `lib/Configuration.php`.

More details can be found in the [API documentation](https://zerobin.dssr.ch/documentation/).

## Unit Tests

For unit tests of the php code the folder `tst/` can be used. Apart from helping to implement new features correctly it helps to keep regressions at bay. By default a code coverage report is generated after phpunit is run, the one of the latest release is [publicly](https://codeclimate.com/github/PrivateBin/PrivateBin/coverage) [available](https://www.codacy.com/app/PrivateBin/PrivateBin/files).

In order to run these tests, you will need the following packages and its dependencies:
* phpunit
* php5-gd
* php5-sqlite
* php5-xdebug

Example installation for Debian and Ubuntu:

    $ sudo aptitude install phpunit php5-mysql php5-xdebug

To run the tests, just change into the `tst/` directory and run phpunit:

    $ cd PrivateBin/tst
    $ phpunit

Additionally there is the `configGenerator`. Based on the configurations defined in its constructor, it generates the unit test file `tst/configuration.php`, containing all possible combinations of these configurations and test for (most) valid combinations. Some of combinations can't be tested with this method, i.e. a valid option combined with an invalid one. Other very specific test cases (i.e. to trigger multiple errors) are covered in `tst/privatebin.php`. Here is how to generate the configuration test and run it:

    $ cd PrivateBin/tst
    $ php configGenerator.php
    $ phpunit configuration.php

Note that it can take an hour or longer to run the several thousand tests.

## Data Model

If you want to create your own data models, you might want to know how the arrays, that you have to store, look like:

```php
public function create($pasteid, $paste)
{
	$pasteid = substr(hash('md5', $paste['data']), 0, 16);

	$paste['data']                      // text
	$paste['meta']['postdate']          // int UNIX timestamp
	$paste['meta']['expire_date']       // int UNIX timestamp
	$paste['meta']['opendiscussion']    // true (if false it is unset)
	$paste['meta']['burnafterreading']  // true (if false it is unset; if true, then opendiscussion is unset)
	$paste['meta']['formatter']         // string
	$paste['meta']['attachment']        // text
	$paste['meta']['attachmentname']    // text
}

public function createComment($pasteid, $parentid, $commentid, $comment)
{
	$pasteid  // the id of the paste this comment belongs to
	$parentid // the id of the parent of this comment, may be the paste id itself
	$commentid = substr(hash('md5', $paste['data']), 0, 16);

	$comment['data']                    // text
	$comment['meta']['nickname']        // text or null (if anonymous)
	$comment['meta']['vizhash']         // text or null (if anonymous)
	$comment['meta']['postdate']        // int UNIX timestamp
}
```

## Composer

If you need to execute composer, because you e.g. want to include or update the dependencies of PrivateBin, please run this command:

```shell
composer install --no-dev --optimize-autoloader
```

Note that the `.gitignore` will exclude all non-PHP files in the vendor dir when you create a commit.

## Subresource Integrity for Javascript resources

Because we implemented [Subresource Integrity (SRI)](https://www.w3.org/TR/SRI/) the SRI hashes in the templates need to be regenerated after each change of a javascript file. To make this easy, we implemented a mechanism for this into the unit testing bootstrap process. After changing any javascript file, follow this process:
* edit the javascript file(s)
* run the unit tests as described above
* deploy the updated javascript file(s) _and_ the updated templates on your webserver

Of course you also manually adjust the hashes in the template files. For more information how to do this [have a look at this article](https://scotthelme.co.uk/subresource-integrity/).