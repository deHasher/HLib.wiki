# Сборка и решение проблем

## Сборка из исходников

### Требования

- Git.
- JDK 21 для полного build: локальный compile-only JAR Nexo имеет class file version 65, и CI также использует Java 21.
- Доступ к Maven Central, PaperMC и репозиториям optional API.
- Локальные compile-only JAR из каталога `libs/`, уже присутствующие в репозитории.

Исходники компилируются с `sourceCompatibility` и `targetCompatibility` Java 17, а compile dependency проекта зафиксирована на Paper API `1.17-R0.1-SNAPSHOT`. Paper descriptor при этом объявляет API `1.21`. Готовый HLib имеет bytecode 17, но полная сборка этого репозитория на JDK 17 не проходит из-за Java 21 bytecode локальной Nexo-зависимости.

### Windows

```powershell
git clone https://github.com/deHasher/HLib.git
Set-Location HLib
.\gradlew.bat clean build
```

### Linux и macOS

```bash
git clone https://github.com/deHasher/HLib.git
cd HLib
chmod +x gradlew
./gradlew clean build
```

Результат: `result/HLib.jar`.

`build` зависит от `shadowJar`. Перед компиляцией Gradle копирует Java-файлы в generated sources и заменяет токены `${...}` значениями из `gradle.properties`. Тем же способом заполняются `plugin.yml`, `paper-plugin.yml` и Velocity metadata.

## Что входит в JAR

Shadow JAR включает Jedis, Commons Pool, HikariCP, Gson, SnakeYAML, MySQL Connector/J, MariaDB driver, GeoIP/MaxMind, NBT API, dnsjava и Vorbis core. Только NBT API relocates в namespace HLib; остальные библиотеки потенциально могут пересечься по версиям с окружением.

Paper, Velocity, ProtocolLib и API hook-плагинов являются `compileOnly` и внутрь HLib не входят. Используйте официальные дистрибутивы и соблюдайте лицензии сторонних компонентов; файлы из `libs/` не являются runtime-набором для копирования на сервер.

## Проверки проекта

Проверенный локально процесс:

```text
clean → generateTokenizedJava → compileJava → processResources → jar → shadowJar → build
```

В текущем репозитории нет `src/test`, поэтому Gradle сообщает `test NO-SOURCE`. Успешный `build` подтверждает компиляцию и упаковку, но не совместимость каждой интеграции с реальным сервером.

GitHub Actions собирает проект на Temurin 21, создаёт или обновляет release и принудительно перемещает тег `v<version>` на текущий commit. Один и тот же version tag не следует считать неизменяемым артефактом.

## Сетевое поведение при загрузке

Загрузка класса `Tools` выполняет DNS и HTTP-проверки служебных режимов. На системах, отличных от Windows, entrypoint дополнительно проверяет `https://api.dehasher.net/plugins`.

Если проверка обновления не вернула данные, HLib вызывает shutdown всей платформы. При наличии новой версии HLib скачивает JAR, заменяет текущий файл и также завершает платформу для перезапуска. В `info.yml` нет флага отключения updater.

Разрешите исходящие DNS/HTTPS-запросы и заранее проверьте доступность endpoint в закрытой сети.

## Частые проблемы

| Симптом | Причина | Решение |
|---|---|---|
| `UnknownDependencyException: HLib` | HLib не установлен или имя зависимости неверно | Положите `HLib.jar` в корень `plugins/`, объявите `HLib` в descriptor и полностью перезапустите сервер |
| Класс HLib компилируется, но недоступен на Paper | Paper plugin classpath изолирован | Добавьте `dependencies.server.HLib` с `join-classpath: true` |
| `NoClassDefFoundError: PlaceholderAPI` при создании предмета | `ItemBuilder` вызывает PAPI напрямую | Установите PlaceholderAPI и добавьте его API в compile classpath |
| `NoClassDefFoundError` из hook-класса | API optional-плагина отсутствует | Установите плагин, добавьте его API как `compileOnly` и проверяйте `Plugin.X.isEnabled()` после загрузки |
| Строка не приходит игроку Velocity | String path использует незарегистрированный `hlib:main` | Передавайте `Informer.component(...)` либо используйте native Velocity `sendMessage` |
| Сервер останавливается при старте HLib | Сервис обновлений недоступен на non-Windows | Проверьте DNS, HTTPS, proxy/firewall и `https://api.dehasher.net/plugins` |
| Новый `HCommand*` падает на `Permission.getEnum` | Автосгенерированного permission нет в enum HLib | Используйте native command API или добавьте permission в исходники HLib |
| Команда создана, но не появилась | Constructor хранит объект, но не регистрирует его | Зарегистрируйте команду в `CommandMap`/`CommandManager` самостоятельно |
| SQL тормозит сервер | Query API синхронный | Выполняйте запрос через async scheduler и возвращайте Bukkit-операции в sync thread |
| Packet getter/setter падает после обновления | Изменилась структура Minecraft/ProtocolLib | Сверьте PacketType, ProtocolLib и wrapper, затем протестируйте на целевой версии |
| Первый YAML save падает | Provider ещё не инициализирован | Сначала вызовите `load()`, затем при `false` — `save()` и повторный `load()` |

## Ограничения, которые важно учитывать

- Paper loader ниже 1.21 не поддерживает `paper-plugin.yml` HLib; совместимость через classic Bukkit/Spigot loader отдельно не подтверждена.
- Folia region scheduler не используется; совместимость с Folia не заявляется.
- Общий Scheduler facade предоставляет только async-методы; Bukkit sync API находится в `Scheduler.Bukkit`.
- HLib содержит много глобального static state. Избегайте повторной инициализации и очищайте созданные вами задачи/подписки.
- `Requestor` корректно планирует срок практически только с `TimeUnit.SECONDS`.
- Config-массивы загружаются некорректно; используйте `List`.
- HTTP helpers, часть hook-методов и все DB query синхронны.
- `Plugin.isEnabled()` кэширует первый результат, поэтому ранняя проверка может навсегда сохранить `false`.
- Packet wrappers — version-sensitive low-level API, а не стабильная замена ProtocolLib.

## Диагностика перед issue

Соберите следующую информацию:

1. Версию HLib и ссылку на release.
2. Java runtime из `java -version`.
3. Точную версию Paper/Velocity и Minecraft.
4. Версии optional-плагинов, которых касается ошибка.
5. Полный stack trace без обрезки.
6. Минимальный код вызова HLib.
7. Результат `./gradlew clean build --stacktrace` для ошибки сборки.

Репозиторий: [github.com/deHasher/HLib](https://github.com/deHasher/HLib)

## Лицензия

Исходный код HLib распространяется по [GNU GPL-3.0](https://github.com/deHasher/HLib/blob/master/LICENSE).
