1. Прочитать Issue #1, здесь будет использоваться информация оттуда (discordClient и Snowflake).
2. Инициализируем последнее прочитанное сообщение:
```java
    this.lastSnowflake = Snowflake.of(Instant.now());
```
2. При помощи getMessagesAfter считываем из канала сообщения, написанные после последнего прочитанного сообщения и обновляем его:
```java
    @Scheduled(fixedRate = 2000)
    public void readMessage() {
        List<MessageData> messages = discordClient.getChannelById(channelId)
                .getMessagesAfter(lastSnowflake)
                .toStream().toList();
        messages.forEach(messageHandler::handleMessage);
        if (!messages.isEmpty()) lastSnowflake = Snowflake.of(messages.get(messages.size() - 1).id());
    }
```
> Здесь fixedRate - время в мс - периодичность считывания сообщений. Для обработки сообщения используется метод handleMessage.
3. Пример простейшей реализации метода handleMessage:
```java
    public void handleMessage(MessageData message) {
        if (validMessage(message))
            messageWriter.writeMessage(createAnswer(message));
    }

    private boolean validMessage(MessageData message) {
        return message.content().contains("встреча");
    }

    private String createAnswer(MessageData message) {
        return "<@" + message.author().id() + ">" + " Создана!";
    }
```
4. Content сообщения сгенерирован, далее его можно отправить в канал или лично пользователю.