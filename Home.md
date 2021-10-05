Welcome to the bato-starter-kit wiki!


### Развертывание проекта на примере bato-starter-kit

1) создаем локально папку где будет находиться проект, (у меня это `c:\OpenServer\domains\bato`)
2) клонируем проект с гита: `git clone https://github.com/Batoworkspace/bato-starter-kit`
3) переходим в корень проекта `cd .\bato-starter-kit\`
4) переключаемся(создаем) новую ветку, `git checkout -b "start-project"`
5) устанавливаем composer. пишем `composer install`
6) переходим в папку с темой `cd .\web\app\themes\sage\`
7) устанваливаем в папке с темой composer и yarn. пишем `composer install`, потом `yarn install`
8) путь домена указываем на папку web: `\bato\bato-starter-kit\web`

---

 9) создаем локально БД
10) в корне проекта находим файлик `.env.example` - переименовывем его на .env. и меняем эти значения `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `WP_HOME`. в моем случае получилось так:

```plaintext
DB_NAME='bato'
DB_USER='root'
DB_PASSWORD='root'

Or you can use a DSN (database source name)
In this case you can leave empty variables DB_NAME, DB_USER, DB_PASSWORD, DB_HOST
DATABASE_URL=mysql://database_user:database_password@database_host:database_port/database_name

Optional database variables
DB_HOST='localhost'
DB_PREFIX='wp_'

WP_ENV='development'
WP_HOME='http://bato.loc'
WP_SITEURL="${WP_HOME}/wp"
```

11) переходи по адресу сайта и устанавливаем WP, если нет БД для импорта

### Настройка скриптов для конкретных страниц на примере шаблона страницы Contacts

\-- Общие скрипты, для всех страниц описываем в файле `\web\app\themes\sage\resources\assets\scripts\routes\common.js`

1) В папке с темой `\web\app\themes\sage\resources\views `создаем шаблон для страницы `template-contacts.blade.php`

это будет шаблон для странцы Contacts

2) в папке `\web\app\themes\sage\resources\assets\scripts\routes` создаем файл скрипта `templateContacts.js` с содержимым.

```
export default { 
    init() {

    }, 
};
```

все скрипты описуем внутри функции init()

3) в файле `\web\app\themes\sage\resources\assets\scripts\main.js`

добавляем строки `import templateContacts from './routes/templateContacts';`

и добавлям иницализацию в Router, должно получится вот так:

```plaintext
// import external dependencies
import 'jquery';

// Import everything from autoload
// import './autoload/**/*'

// import local dependencies
import Router from './util/Router';
import common from './routes/common';
import home from './routes/home';
import aboutUs from './routes/about';
import templateCustom from './routes/templateContacts';

/** Populate Router instance with DOM routes */
const routes = new Router({
  // All pages
  common,
  // Home page
  home,
  // About Us page, note the change from about-us to aboutUs.
  aboutUs,
    
  templateContacts,
});

// Load Events
jQuery(document).ready(() => routes.loadEvents());
```


### Настройка стилей для конкретных страниц на примере страницы Contacts\

1) У страницы Contacts - `slug` также `contacts`. файл создаем с таким же названием

2) в папке `\bato-starter-kit\web\app\themes\sage\resources\assets\styles\layouts` создаем файл `_contacts.scss`

3) в файле `\bato-starter-kit\web\app\themes\sage\resources\assets\styles\main.scss` добавляем строку `@import "layouts/contacts";`

4) все ок. файл подключается, за исключением ошибки `error Command failed with exit code 3221225477`. Это к Мукуте, как мастеру сборок.

