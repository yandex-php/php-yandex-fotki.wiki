Документация: [получение OAuth-токена](http://api.yandex.ru/fotki/doc/overview/oauth-token.xml)

Получить токен можно как описано [здесь](https://tech.yandex.ru/oauth/doc/dg/tasks/get-oauth-token-docpage/).
Полученный токен укажите в своем коде:
```php
<?php
$api = new \Yandex\Fotki\Api('{login}');
$api->oauth('{token}');
```