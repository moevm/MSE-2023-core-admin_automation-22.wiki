1. Для отправки сообщения определённому пользователю, сначала необходимо получить Id получателя:
```java
    public void handleMessage(MessageData message) {
        if (validMessage(message))
            messageWriter.writeMessageToUser(createAnswer(message), message.author().id());
    }
```
> В данном случае получаем Id пользователя при помощи `message.author().id()`
2. Теперь необходимо получить Id приватного канала общения с пользователем и отправить туда сгенерированное сообщение:
```java
    public void writeMessageToUser(String content, Id userId) {
        Id privateChannelId = discordClient.getUserById(Snowflake.of(userId))
                .getPrivateChannel()
                .block()
                .id();
        writeMessage(content, privateChannelId.asLong());
    }

    public void writeMessage(String content, long channelId) {
        discordClient.getChannelById(Snowflake.of(channelId))
                .createMessage(content).block();
    }
```