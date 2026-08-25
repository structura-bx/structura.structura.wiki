# Публичное API

Точка входа для шаблонов, компонентов, импорта и миграций — фасад
`Structura\Structura\Blocks`. Чтение и запись идут от одного объекта, поэтому адресация у
них общая.
 
## Адресация

```php
use Structura\Structura\Blocks;

Blocks::element(42);                    // элемент по ID
Blocks::element('news', 'summer-sale'); // инфоблок (ID/CODE) + CODE элемента
Blocks::element(7, 42);                 // инфоблок + ID элемента, со сверкой принадлежности

Blocks::section(15);                    // раздел по ID
Blocks::section('news', 'shoes');       // инфоблок + CODE раздела
```

Один аргумент — ID сущности. Два — инфоблок плюс сущность: `CODE` уникален лишь
внутри инфоблока, поэтому без инфоблока не резолвится. Числовой второй аргумент
считается ID и **проверяется на принадлежность** инфоблоку — это способ спросить
«элемент именно этого инфоблока». 

## Чтение

```php
use Structura\Structura\Blocks;

$data = Blocks::element(42);

$banner  = $data->block('banner');       // значения первого экземпляра или null
$gallery = $data->instances('gallery');  // все экземпляры multiple-блока
$data->has('banner');                    // bool
$data->codes();                          // какие блоки есть на сущности
$data->all();                            // плоский список экземпляров в порядке SORT
$data->isEmpty();                        // блоков нет или сущность не найдена
```

Что важно:

- значения **сырые**: `Image`/`File` → ID файла, `Gallery` → путь,
  `IblockElement` → ID элемента;
- `config` блока при чтении **не грузится**: значения отдаются как в БД,
  пропущенные ключи полей **не достраиваются** и `->default()` не подставляется —
  список полей и умолчания знает вызывающий код;
- блок, у которого удалён или сломан `config.php`, **всё равно читается** :
  чтение api сайта не зависит от целостности конфигурации и не роняется ею;
- `all()` — **плоский список** в порядке `SORT` (`['blockCode' => …,
  'instanceId' => …, 'data' => …]`);
- у каждой строки контейнера (`Repeater`, элемент `Flexible`) есть ключ `_id` —
  устойчивый идентификатор строки. Он переживает перестановку строк, поэтому
  годится как ключ для своих привязок; `Group` — один объект, а не строка, и
  своего `_id` не имеет.

## Запись

```php
use Structura\Structura\Blocks;

$result = Blocks::element(42)->save('banner', [
    'title'  => 'Летняя распродажа',
    'slides' => [['caption' => 'Слайд 1', 'picture' => 17, 'bg' => '#ff0000']],
]);

if (!$result->isSuccess()) {
    print_r($result->getErrorMessages());
}
```

```php
Blocks::element('news', 'summer')->save('banner', $values);  // та же адресация
Blocks::element(42)->save('gallery', ['name' => 'A'], 'g1'); // экземпляр multiple-блока
Blocks::element(42)->delete('banner');                       // вместе с историей
Blocks::section(15)->save('banner', $values);
```

### Значения передаются целиком

Как и в админке, сохраняется весь блок, а не отдельные поля. Чтобы поправить
одно поле — прочитайте блок, измените массив, отдайте обратно:

```php
$data   = Blocks::element(42);
$banner = $data->block('banner');

$banner['title'] = 'Новый заголовок';
$data->save('banner', $banner);

$fresh = $data->reload();   // прочитанное — снимок, сам он не обновляется
```

### ⚠️ Политики полей из кода не применяются


### Что при этом работает

| | |
|---|---|
| Валидация | да — записать мусор нельзя, при ошибке в БД ничего не ложится |
| Правило `unique`-группы | да |
| События полей | да |
| История ревизий | да, если включена у блока |
| Проверка прав пользователя | нет — доверенный API |
| Политики полей | нет |

## События полей

На каждое изменение поля поднимается событие модуля `structura.structura` с
типом `<код блока>:<код поля>:<add|update|delete>`:

```php
\Bitrix\Main\EventManager::getInstance()->addEventHandler(
    'structura.structura',
    'banner:title:update',
    static function (\Bitrix\Main\Event $event) {
        $p = $event->getParameters();
        // $p['old'], $p['new'], $p['entityType'], $p['entityId'], $p['instanceId']
    }
);
```

| Событие | Когда |
|---|---|
| `add` | поле получило значение впервые |
| `update` | значение изменилось |
| `delete` | значение убрали или удалили экземпляр блока |

События поднимаются и при записи через публичное API — это часть сохранения, а
не UI.

## События блока

Помимо событий полей, модуль поднимает события уровня **блока** — на сохранение и
удаление экземпляра. Имя события фиксированное, блок и сущность лежат в
параметрах, поэтому один обработчик слушает все блоки или отбирает нужный по
`blockCode`.

| Событие | Когда | Вето |
|---|---|---|
| `OnBlockBeforeSave` | до записи экземпляра | да |
| `OnBlockAfterSave` | после успешной записи | — |
| `OnBlockBeforeDelete` | до удаления экземпляра | да |
| `OnBlockAfterDelete` | после удаления | — |

`before`-событие может **запретить** операцию: обработчик возвращает
`EventResult` типа `ERROR`, и сохранение/удаление отклоняется с его сообщением
(как ядровое `OnBeforeIBlockElementAdd`, где `return false` блокирует). Так из
кода запрещаются создание, обновление и удаление:

```php
use Bitrix\Main\EventResult;

\Bitrix\Main\EventManager::getInstance()->addEventHandler(
    'structura.structura',
    'OnBlockBeforeDelete',
    static function (\Bitrix\Main\Event $event) {
        $p = $event->getParameters();
        if ($p['blockCode'] === 'settings') {
            return new EventResult(EventResult::ERROR, ['message' => 'Этот блок удалять нельзя.']);
        }
    }
);
// аналогичный код
\Bitrix\Main\EventManager::getInstance()->addEventHandler(
    'structura.structura',
    \Structura\Structura\Event\BlockEvent::BEFORE_DELETE,
    static function (\Bitrix\Main\Event $event) {
        $p = $event->getParameters();
        if ($p['blockCode'] === 'settings') {
            return new EventResult(EventResult::ERROR, ['message' => 'Этот блок удалять нельзя.']);
        }
    }
);
```

Параметры `*Save`: `blockCode`, `entityType`, `entityId`, `instanceId`,
`language`, `isNew` (`true` — размещается новая копия, то есть создание; `false`
— правка существующей), `old`, `new`. Параметры `*Delete`: те же, кроме
`isNew`/`language`/`new`, плюс `old` со снятыми значениями.

Отличать создание от обновления — по `isNew` в `OnBlockBeforeSave`: запретить
только создание (`isNew === true`) или только правку (`isNew === false`) можно
одним обработчиком.

События поднимаются и при записи через публичное API. Каскадная уборка при
удалении самой сущности (элемента/раздела) события блока **не** поднимает —
элемента уже нет, и вето там оставило бы значения-сироты; события полей
`:delete` при этом идут как обычно.

## Более низкий уровень

`Blocks` — тонкая обёртка над `Structura\Structura\Service\ValueService`. Если нужен
контроль, которого фасад не даёт (комментарий к ревизии, автор изменения, откат
к конкретной ревизии), работайте с сервисами напрямую:

| Сервис | Зачем |
|---|---|
| `Service\ValueService` | `get`, `save` (с политиками), `saveSystem` (без), `delete`, `listInstances`, `reorder` |
| `Service\RevisionService` | `listFor`, `get`, `rollback`, `countFor` |
| `Service\CopyService` | копия всего элемента; файлы общие или дублируются (настройка `copy_files`) |
| `Service\EntityPurge` | уборка значений, переводов, ревизий и файлов при удалении сущности |
| `Config\Loader` | чтение конфигураций блоков, группы, дерево |

⚠️ У `ValueService::save` политики применяются от лица текущего пользователя.
Для импорта нужен `saveSystem` — или просто `Blocks`.
