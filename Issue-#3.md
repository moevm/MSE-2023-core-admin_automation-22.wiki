1. Создаём Spring-Boot проект (при помощи spring-initialzr или intellij IDEA). В зависимости включаем spring-boot-starter-web.
2. Добавляем в pom.xml 
```xml
    <dependency>
        <groupId>com.discord4j</groupId>
        <artifactId>discord4j-core</artifactId>
        <version>3.2.3</version>
    </dependency>
```
3. Создаём DiscordClient. В отличие от GatewayDiscordClient, данный класс предоставляет интерфейс для взаимодействия с дискордом по схеме запрос-ответ, а не при помощи прослушивания ивентов.
```java
    @Bean
    public DiscordClient discordClient() {
        return DiscordClient.create("example token");
    }
```
> Вместо "example token" необходимо подставить токен бота (см. гайд https://discord.com/developers/docs/getting-started).
4. Методы, который предоставляет DiscordClient представлены здесь: https://javadoc.io/doc/com.discord4j/discord4j-core/3.0.10/discord4j/core/DiscordClient.html
Самые важные на мой взгляд: getMessageById(), getChannelById(), getUserById() - эти методы используются для получения сущностей, над которыми можно выполнять необходимые операции.

