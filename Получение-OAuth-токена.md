Документация: [получение OAuth-токена](http://api.yandex.ru/fotki/doc/overview/oauth-token.xml)

Получить токен можно [здесь](http://dmkuznetsov.github.io/php-yandex-fotki/).
Полученный токен укажите в своем коде:
```php
<?php
$api = new \Yandex\Fotki\Api('{login}');
$api->oauth('{token}');
```