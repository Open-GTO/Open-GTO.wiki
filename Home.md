# Open-GTO

Open-GTO – свободный, некоммерческий проект, направленный на создание по-настоящему весёлого игрового режима в экосистеме SA-MP. Проект является продолжением разработки популярного в своё время игрового режима GTO (Grand Theft Online), версии v0.6.0.

# "Ночные" сборки

Периодически собираются сборки игрового режима в полной комплектации (сервер, плагины). Скачать их можно [здесь](https://mega.nz/#F!5IB0RDIB!CiFTx7NlF8mgyXckI76aJw) (чтобы определить последнюю сборку сортируйте их по дате).

# Самостоятельная сборка и запуск

Загрузка всех исходных кодов:
```
git clone --recursive https://github.com/Open-GTO/Open-GTO.git
```
(или вы можете использовать [GitHub Desktop](https://desktop.github.com/))

Для сборки необходимо запустить **!compile.bat** (если вы используете Windows) или **!compile.sh** (если вы используете GNU/Linux).

Для запуска сервера необходимо скачать последнюю версию сервера с сайта [sa-mp.com](http://sa-mp.com/download.php) и скопировать файл сервера **samp-server.exe** (для Windows) или **samp03svr** (для GNU/Linux) и файл конфигурации **server.cfg** в каталог **Open-GTO/**. Также, необходимо скачать плагины [Streamer](https://github.com/samp-incognito/samp-streamer-plugin/releases) и [sscanf2](http://forum.sa-mp.com/showthread.php?t=570927) и поместить **.dll** (для Windows) и **.so** (для GNU/Linux) файлы в каталог **plugins/**. Не забудьте прописать плагины и название режима в файл конфигурации сервера **server.cfg** ([инструкция по этому файлу](http://wiki.sa-mp.com/wiki/Server.cfg)).