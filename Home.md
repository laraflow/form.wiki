# Welcome to Form Wiki!

### Introduction
``hafijul233/form`` is a collection of [Laravel Collective/HTML](https://packagist.org/packages/laravelcollective/html) components.
it was initially planed to create only [Bootstrap4](https://getbootstrap.com/) form element styles.

### Features
This package has basic form element style that is supported by bootstrap.
Some basic form styles are given below: 
* Normal
* Icon Input Grouped
* Horizontal Columned
* Inline Elements

### Getting Start
To get start using this package follow these instructions.
* First install this package using composer
```shell
composer require hafijul233/form
```
* After installation, we need to publish the configuration file
```shell
php artisan vendor:publish --tag=form-config
```
* To make sure please run cache clear command (Optional)
```shell
composer dump-autoload
```
* Done. Now you can fully utilize every form elements from these package