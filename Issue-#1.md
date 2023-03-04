1. Создаём объект DiscordClient:

```java
@Bean
    public DiscordClient discordClient(@Value("${discord.token}") String token) {
        return DiscordClient.create(token);
}
```
> Про получение токена и добавление бота на сервер см. ссылку https://discord.com/developers/docs/getting-started

2. Получаем snowflake канала:

![image](https://user-images.githubusercontent.com/71669375/222894586-dab238df-331d-407a-879f-24bf724f52db.png)

> Для этого необходимо включить режим разработчика (настройки -> расширенные -> режим разработчика)

3. Получаем канал по id и пишем в него сообщение:

```java
    public void writeMessage(String content, long channelId) {
        discordClient.getChannelById(Snowflake.of(channelId))
                .createMessage(content)
                .block();
    }
```
