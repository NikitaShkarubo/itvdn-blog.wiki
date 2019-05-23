Installation

```
Commands

composer create-project symfony/website-skeleton website-skeleton

php bin/console make:controller
php bin/console make:entity
php bin/console make:form

php bin/console doctrine:database:create
php bin/console make:migration
php bin/console doctrine:migrations:migrate
```