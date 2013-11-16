Документация: [получение Fimp-токена](http://api.yandex.ru/fotki/doc/concepts/fimptoken.xml)

**Fimp-авторизация отмечена как deprecated!**

```php
<?php
$api = new \Yandex\Fotki\Api($login);

$auth = null;
try {
    $api->auth('password');
    $auth = $api->getAuth();
} catch (\Yandex\Fotki\Exception\ServerError $ex) {
    // серверная ошибка яндекса (при авториации случается достаточно часто)
} catch (\Yandex\Fotki\Exception\Api\Auth $ex) {
    // ошибка авторизации
}
if (!empty($auth)) {
    $token = $auth->getToken();
    // можно сериализовать и сохранить объект
    file_put_contents('auth.txt', serialize($auth));
    // а потом использовать
    $auth = unserialize(file_get_contents('auth.txt'));
}
```