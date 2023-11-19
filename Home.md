# Microfrontends

## Микрофронтенды

![image](https://github.com/chagins/microfrontends/assets/46863533/286a735c-b870-4499-9f91-2fca932d7963)

![image](https://github.com/chagins/microfrontends/assets/46863533/c651570f-0be8-4d96-9d53-88f7a03f98d1)

![image](https://github.com/chagins/microfrontends/assets/46863533/f763a3eb-1306-4e5a-9e74-bafe96ba1558)

## Интеграция

![image](https://github.com/chagins/microfrontends/assets/46863533/6e57cbf9-0582-4917-8b59-b56269c4702a)

## Микрофронтенды в Webpack

### ModuleFederationPlugin setup

Настройка плагина в MFA "container" и в MFA "products":

- В "products" настраивается экспорт: алиас, имя файла, имя модуля и куть к нему.
- В "container" настраивается подключение к удаленному приложению "products": алиас, имя модуля, адрес и имя файла. Затем подключенный модуль импортируется в код "container".

![image](https://github.com/chagins/microfrontends/assets/46863533/4537bc8a-b384-4552-940f-ffccf03db79a)

### ModuleFederationPlugin module sharing

#### Использование приложениями одной и той-же версии библиотеки

В тех случаях когда подключаемые MFA приложения используют одни и те-же библиотеки, можно избежать повторной загрузки файлов для каждого экземпляра.

![image](https://github.com/chagins/microfrontends/assets/46863533/269a092a-cbdc-4e95-a1d8-ee769f50fefe)

Приложение "container" может определить, что требуется одна и таже библиотека и выполнить загрузку только одной копии.

![image](https://github.com/chagins/microfrontends/assets/46863533/acfb3b2f-c0fd-43f9-aa4f-21f608c1af92)

До настройки шэринга в devtools: network видно, что с адресов двух приложений ("cart" и "products") происходит загрузка библиотеки "faker".

![image](https://github.com/chagins/microfrontends/assets/46863533/d3712a56-d9c8-4db7-8553-cb5a4d84c0c0)

Включение shared модулей.

![image](https://github.com/chagins/microfrontends/assets/46863533/53cc9a3b-8af5-4cae-9ecb-ba2c4ce70550)

После настройки шэринга загружается только один экземпляр библиотеки

![image](https://github.com/chagins/microfrontends/assets/46863533/9b455ce4-1628-4847-b19f-b321ac190c77)

#### Использование приложениями одной и той-же библиотеки, но разной версии

Если приложениям нужна одна и та-же библиотека, но разных версий, это не вызовет проблем, так как плагин в "container" проверяет версии и в случае их расхождения загружает оба экземляра библиотек.

![image](https://github.com/chagins/microfrontends/assets/46863533/895b6c8c-fb12-47a6-9b8e-1879c720f65a)
![image](https://github.com/chagins/microfrontends/assets/46863533/310d3f5a-279a-4b79-b755-da0b486d8857)

#### Совместимость версий шэринг библиотек

Совместимость библиотек работает по принципу версионности NPM (https://docs.npmjs.com/about-semantic-versioning).
Т.е. если например указать в package.json MFA#1 deps `"moment": "^1.7.2"`, то это будет означать, что MFA#2 поставляющееся с библиотекой `moment` другой минорной версии исключит повторную загрузку. Будет загружена одна копия библиотеки.

![image](https://github.com/chagins/microfrontends/assets/46863533/7baf2e52-550e-422b-bf43-ca56923ebc7c)

#### Singleton

В некоторых случаях требуется обеспечить единственный экземпляр библиотеки (например react).
Чтобы реализовать такую задачу нужно использовать object синтаксис записи shared раздела с указанием св-ва `singleton`.
![image](https://github.com/chagins/microfrontends/assets/46863533/bbd6baaa-e7b2-45d5-a244-69fd55825617)

Если другое приложение будет предоставлять такую-же библиотеку несовместимой версии, будет загружена только одна singleton версия. В контейнере можно будет увидеть ошибку:

![image](https://github.com/chagins/microfrontends/assets/46863533/cfb7244e-95bb-4eff-954b-0f607331d5b4)

network: 
![image](https://github.com/chagins/microfrontends/assets/46863533/7d6888db-87da-4d75-9b9f-41b9275d604e)

#### MFA APP execution context

В описанном на скрине варианте каждое приложение запускается в своем корневом div элементе. 
В процессе разработки каждое MFA содержит свой index.html файл.
Но в production режиме, приложение - контейнер загружает код javascript других MFA с предоставлением необходимых div root элементов в одном index.html для всех.

![image](https://github.com/chagins/microfrontends/assets/46863533/55db25a8-478a-494f-b745-94face51a0c9)

Здесь есть проблема с тем, что команда разработки одного из MFA приложения, например "products" не может гарантировать, что в MFA "container" будет необходимый `div` с нужным `id`. А также нужно учесть такой вариант, что иногда загружаемое приложение не должно быть запущено сразу при старте основного.

#### MFA APP execution context mount function

В качестве решения можно использовать mount ф-ию, которая принимает в качестве аргумента html элемент, в котором будет выполнен рендеринг приложения.
Также здесь происходит определение контекста: если сборка в режиме development и присутствует контейнер для локальной разработки - значит запуск происходит в режиме изоляции, и требуется запустить маунт локально. Иначе приложение экспортируется, маунт будет вызван из вне.

![image](https://github.com/chagins/microfrontends/assets/46863533/c9f3bd97-c137-4940-8828-fbb67491b8ef)
