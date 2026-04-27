👷 **Please note**: This is a work in progress, so this guide may change.

## 1. Сделать резервные копии скриптов и базы данных

## 2. Скачать и установить новое клиентское приложение

## 3. Обновить скрипты серверной части:

### Обновление докер-контейнера
- Если используете докер контейнер, то просто скачиваете образ и перезапускаете контейнер.

### Обновление скриптов вручную
- Скачиваете скрипты и делаете перезапись папки **core**

## 4. Обновить файлы на сервере
- Перенести базовые константы из скрипта **config.php** в файл **config.json**. Важно! не забудьте закрыть доступ к файлу **config.json** в файле **.htaccess**.
- Изменить названия констант, теперь они начинаются с префикса **MELBIS_**
- Удалить константы: **MELBIS_VERSION_CACHE** и **MELBIS_OBFUSCATE_URL**
- Переименовать **SHOP_CHARSET** в **MELBIS_CHARSET**
- Добавить константы: **MELBIS_ROOT** (/), **MELBIS_CACHE** (True), **MELBIS_BUILD** (1), **MELBIS_ENGINE** (MyISAM), **MELBIS_ENGINE_TEMP** (Memory)

## 5. Запустить клиентское приложение и выполнить

### Система/Пользователи -> Операции и права доступа
- Проектирование
  -  Среда разработки
    -  Работа с файлами
       - **ИЗМЕНИТЬ** Загрузить перечень **SCRIPTS_TREE_LOAD**  
       - **ДОБАВИТЬ** Обновить структурные данные **SCRIPTS_STRUCTURE_REFRESH**
 - Инсталляция
    - **ДОБАВИТЬ** Установка языка настроек **SERVER_SET_LANG**

### Зайти в "Среда разработки" и внести изменения:
- рекомендуется обновить стандартные и демонстрационные скрипты-модули: **melbis_inc.php, melbis_inc_auth.php, melbis_inc_std.php** и т.д.
- заменить в своих скриптах глобальные переменные **$gGet, $gPost, $gFiles, $gServer на  $_GET, $_POST, $_FILES, $_SERVER**. 
- заменить в своих скрипта новые названия констант конфигурации. 
- заменить в своих скриптах **MELBIS_INC** на require_once
- для отлавливания ошибок разместить в корень сайта пустой файл error.save, в этом случае будет вестись журнал ошибок в двух файлах в корне сайта: **_error_back.log** и **_error_front.log**. Важно! Не забудьте закрыть к ним доступ в файле **.htaccess**!
- скрипт **lazy.php** можно удалить теперь можно использовать единую точку входа - скрипт **index.php**
- изменить в скрипте **index.php**:
  - удалить строку **require_once('config.php')**;
  - удалить переменную **$gSession** (доступ к переменным сессии теперь через Parser), оставить просто **$gParser->DefineSession('MELBIS_SHOP');** Переписать соответствующие свои скрипты.
  - изменить порядок переменных парсера согласно нового стиля: **$gParser->Run($entry_point, $entry_param);**
  - удалить старый метод для lazy-скриптов: **$gParser->ParseLazy()**
  - изменить новый вызов классов с учетом namespace:
    - $gDb = new \Melbis\MelbisShop\MySql('MELBIS_INC_halt');
    - $gParser = new \Melbis\MelbisShop\Parser('MELBIS_INC_halt', $gDb);
  - обратить внимание на новые методы парсера установки языка и группы шаблонов: **$gParser->LanguageSet**  и  **$gParser->TemplateSet**
- убрать глобальные переменные, они заменены на константы: $gSitePath = MELBIS_PATH, $gUseCache = MELBIS_CACHE, $gTemplate = MELBIS_TEMPLATE, $gBuild = MELBIS_BUILD
- изменить старые и обновить новые системные ключи в шаблонах: **{LANG}, {ROOT}, {BUILD}, {TEMPLATE}, {TIME_ZONE}, {PHPSESSID} => {PHP_SESS_ID},{LASTMODIFY} => {LAST_MODIFY}**
- при необходимости установить новые параметры модулей для системы кеширования **Trick** и **Smart**
- включить автоматическую очистку кеша добавив **$gParser->CacheClearAuto()** или рекомендуется добавить крон-скрипт с очисткой кеша по расписанию, используя методы: **$gParser->CacheSmartReset(), $gParser->CacheBaseClear(), $gParser->CacheTrickClear()**
- заменить название процедуры сброса кеша модуля: **$gParser->ResetModuleCache()** на **$gParser->UnitCacheReset()**
- заменить параметры вызова методов парсера для работы с блокировками таблиц: **$gParser->SqlTableUnlock($mLine, $mTables)** и **$gParser->SqlTableLock($mLine, $mTables)**. Теперь необходимо указывать строку вызова, а также имя таблиц с четом префикса {DBNICK}
- обратить внимание на новую систему кешированию, когда время изменения таблиц фиксируются в APCu памяти:
   - если Вы не используете готовый docker-контейнер Melbis Shop, то проверьте, что у Вас установлено PHP расширение APCu. Причем обратите внимание, что сам PHP должен работать как модуль Apache или FPM, иначе данные буду теряться.
   - Вы можете скачать скрипт от разработчиков PHP для контроля и мониторинга APCu: https://github.com/krakjoe/apcu/blob/master/apc.php
   - при работе программы Melbis Shop с таблицами сервера время изменения таблиц фиксируется автоматически
   - при вызове методов парсера: $gParser->SqlUpdate(), $gParser->SqlInsert() и $gParser->SqlDelete() изменения таблиц фиксируются автоматически
   - если Вы производите изменение данных в сложных запросах через метод $gParser->SqlQuery, то эти изменения необходимо зафиксировать через вызов метода $gParser->SqlTableChange($mLine, $mTables, $mCheckAffect = false), последний параметр делает предварительную проверку на то, что данные были действительно изменены.
- если захотите Вы можете перевести таблицы на формат хранения данных InnoDB, это можно сделать автоматически через скрипт, например:
```
// Require
require_once('units/melbis_inc.php');

// Connect to DataBase 
$gDb = new \Melbis\MelbisShop\MySql('MELBIS_INC_halt');
$gDb->Connect(__FILE__, __LINE__);

// Create Parser
$gParser = new \Melbis\MelbisShop\Parser('MELBIS_INC_halt', $gDb);


$command = "SHOW TABLE STATUS";
$store = $gParser->SqlSelect(__LINE__, $command);
foreach ($store as $row)
{
    if ( $row['Engine'] != 'MyISAM' ) continue;
    
    $table = $row['Name'];    
    if ( strpos($table, MELBIS_DB_NICK) === 0 ) 
    {    
        $table = substr($table, strlen(MELBIS_DB_NICK)); 
        $command = "ALTER TABLE {DBNICK}$table ENGINE = InnoDB";
        $gParser->SqlQuery(__LINE__, $command);
    }    
}
```
- если Вы перевели таблицы в формат InnoDB, то Вам доступны методы парсера для работы с транзакциями: SqlBegin, SqlCommit, SqlRollback, SqlTransactionActive  