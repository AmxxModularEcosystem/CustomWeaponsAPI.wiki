# Custom Weapons API

Плагин позволяет создавать кастомное оружие на основе стандартного, изменяя некоторые его атрибуты. Кроме изменения атрибутов CWAPI позволяет расширять возможности оружия через [Способности](https://github.com/orgs/AmxxModularEcosystem/repositories?q=CWAPI-A-), реализованные отдельными плагинами.

CWAPI не имеет какого-либо встроенного механизма выдачи оружия, этим занимаются сторонние плагины.

## Пример выдачи оружия сторонним плагином

Выдача оружия `ExampleWeapon`:

```pawn
CWAPI_Weapons_Give(playerId, CWAPI_Weapons_Find("ExampleWeapon"));
// или
CWAPI_Weapons_GiveByName(playerId, "ExampleWeapon");
```

Если требуется читать имена оружия из конфига для выдачи их в будущем, рекомендуется сразу получать хендлеры оружия, заодно проверяя наличие оружия с такими именами.

```pawn
new weaponName[CWAPI_WEAPON_NAME_MAX_LEN];

// *Чтение названия оружия из кфг в weaponName*
```