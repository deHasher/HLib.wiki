# Быстрый старт

На этой странице HLib устанавливается как отдельный плагин и подключается к вашему проекту только для компиляции. Это позволяет всем вашим плагинам использовать один экземпляр библиотеки и её общие подключения.

## 1. Проверьте окружение

- Для актуальной сборки используйте Java 21.
- Для Paper ориентируйтесь на API 1.21, указанный в `paper-plugin.yml` HLib.
- Для Velocity HLib 5.13 собран с API 3.4.0-SNAPSHOT.
- У сервера должен быть исходящий HTTPS-доступ к `api.dehasher.net` и DNS-доступ для проверки служебных режимов.

JAR имеет bytecode 17, однако CI проекта и актуальная среда Paper 1.21 используют JDK 21. Paper loader ниже 1.21 не поддержит дескриптор HLib с `api-version: 1.21`; совместимость через classic Bukkit/Spigot loader отдельно не подтверждена.

## 2. Установите HLib

1. Скачайте [последний HLib.jar](https://github.com/deHasher/HLib/releases/latest/download/HLib.jar).
2. Скопируйте его в корневой каталог `plugins/` Paper или Velocity.
3. Полностью перезапустите платформу.
4. На Paper выполните `/plugins`, на Velocity — `/velocity plugins`.

На любой ОС, кроме Windows, HLib проверяет обновление до загрузки конфигурации. Если `https://api.dehasher.net/plugins` недоступен, текущая реализация завершает работу всей платформы. Если найдена новая версия, HLib скачивает её поверх текущего JAR и тоже завершает платформу для последующего перезапуска. Флага отключения этой проверки в конфигурации нет.

## 3. Подключите JAR к сборке

Создайте в проекте каталог `libs/` и положите туда тот же `HLib.jar`.

HLib добавляется поверх обычной зависимости Paper API или Velocity API. Локальный JAR не содержит Maven-метаданных и не заменяет API платформы; API используемых hook-плагинов также подключаются отдельно.

### Файл `build.gradle.kts`

```kotlin
dependencies {
	compileOnly(files("libs/HLib.jar"))
}
```

### Файл `build.gradle`

```groovy
dependencies {
	compileOnly files("libs/HLib.jar")
}
```

HLib не имеет официальных Maven-координат. `compileOnly` здесь принципиален: библиотека уже будет загружена платформой как отдельный плагин.

### Локальная установка для Maven

Следующие координаты являются только локальными и создаются этой командой на машине разработчика:

```shell
mvn install:install-file -Dfile=libs/HLib.jar -DgroupId=net.dehasher -DartifactId=hlib -Dversion=5.13 -Dpackaging=jar
```

### Файл `pom.xml`

```xml
<dependency>
	<groupId>net.dehasher</groupId>
	<artifactId>hlib</artifactId>
	<version>5.13</version>
	<scope>provided</scope>
</dependency>
```

## 4. Объявите зависимость плагина

Без декларации зависимости ваш плагин может загрузиться раньше HLib или не получить доступ к его classpath.

### Файл `plugin.yml`

```yaml
depend: [HLib]
```

### Файл `paper-plugin.yml`

```yaml
dependencies:
  server:
    HLib:
      load: BEFORE
      required: true
      join-classpath: true
```

В YAML отступы делаются пробелами, потому что табуляция в отступах YAML недопустима.

### Файл `ExamplePlugin.java` для Velocity

```java
package com.example.plugin;

import com.velocitypowered.api.plugin.Dependency;
import com.velocitypowered.api.plugin.Plugin;

@Plugin(
	id = "example",
	name = "Example",
	version = "1.0.0",
	dependencies = {@Dependency(id = "hlib")}
)
public final class ExamplePlugin {
}
```

Не обращайтесь к HLib из конструктора Velocity-плагина: dependency ещё может быть не готова. Начинайте работу с HLib в обработчике `ProxyInitializeEvent` или позже.

## 5. Отправьте первое сообщение на Paper

### Файл `ExamplePlugin.java`

```java
package com.example.plugin;

import org.bukkit.plugin.java.JavaPlugin;

public final class ExamplePlugin extends JavaPlugin {
	@Override
	public void onEnable() {
		getServer().getPluginManager().registerEvents(new JoinListener(), this);
	}
}
```

### Файл `JoinListener.java`

```java
package com.example.plugin;

import net.dehasher.hlib.Informer;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerJoinEvent;

public final class JoinListener implements Listener {
	@EventHandler
	public void onJoin(PlayerJoinEvent event) {
		Informer.send(
			event.getPlayer(),
			Informer.component("&aHLib подключён. {#ffaa00>}Добро пожаловать!{#ff55ff<}")
		);
	}
}
```

## 6. Отправляйте `Component` на Velocity

### Файл `VelocityMessages.java`

```java
package com.example.plugin;

import com.velocitypowered.api.command.CommandSource;
import net.dehasher.hlib.Informer;

public final class VelocityMessages {
	public static void sendReady(CommandSource source) {
		Informer.send(source, Informer.component("&aHLib готов к работе"));
	}
}
```

Строка, отправленная игроку Velocity, направляется через канал `hlib:main`. HLib создаёт идентификатор этого канала, но не регистрирует канал и не содержит backend listener. `Component` отправляется напрямую и является надёжным вариантом.

## 7. Подключайте только нужные дополнения

Если код импортирует `ProtocolLibHook`, `LuckPermsHook`, `ItemsAdderHook` или другой hook, API соответствующего плагина тоже должно быть в `compileOnly` вашего проекта, а сам плагин — установлен на сервере.

Перед вызовом hook проверяйте его после загрузки всех плагинов:

```java
if (net.dehasher.hlib.data.Plugin.WORLD_GUARD.isEnabled()) {
	boolean canBuild = net.dehasher.hlib.hook.WorldGuardHook.canBuild(player, location);
}
```

Первый результат `Plugin.isEnabled()` кэшируется. Не вызывайте проверку слишком рано, например из статического инициализатора класса.

## Куда дальше

- [Основной API](Core-API) — сообщения, задачи, cooldown, предметы и утилиты.
- [Конфигурации](Configuration) — типизированные YAML-файлы.
- [Базы данных](Databases) — MySQL, MariaDB и Redis.
- [Интеграции](Integrations) — возможности и требования каждого hook.
- [Пакеты](Packets) — ProtocolLib listeners и wrappers.

## Официальные справочники платформ

- [Paper: plugin.yml](https://docs.papermc.io/paper/dev/plugin-yml/)
- [Paper: paper-plugin.yml и classpath dependencies](https://docs.papermc.io/paper/dev/getting-started/paper-plugins/)
- [Velocity: зависимости плагинов](https://docs.papermc.io/velocity/dev/dependency-management/)
- [Paper: требования Java](https://docs.papermc.io/paper/getting-started/)
