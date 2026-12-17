# PollsTelegramBot

A Java desktop application for creating, scheduling and distributing interactive surveys through Telegram.

## Features

- Swing-based survey editor with questions and answer choices.
- Telegram Bot API integration using inline keyboard buttons and callback queries.
- Poll scheduling, timed responses and result collection.
- Manual survey creation and experimental AI-assisted question generation through an external service.

## Technical overview

- Java 23, Maven and Swing
- TelegramBots library
- ScheduledExecutorService and background threads
- OkHttp and JSON processing

`TelegramBot` coordinates Telegram messages and responses; `Poll`, `Question` and `Option` model the survey; the screen classes implement the desktop workflow.

## Local setup

1. Install JDK 23 and Maven.
2. Create your own Telegram bot through [BotFather](https://t.me/BotFather).
3. Configure the `TELEGRAM_BOT_TOKEN` environment variable in your shell or IDE. Do not commit the token.
4. Set the bot username in the application to match your own bot.
5. Run `mvn clean package`, then launch `org.example.Main` from IntelliJ IDEA with Maven dependencies loaded.

The AI-assisted feature relies on an external service and may require separate configuration or access. Manual survey creation is independent of that service.

## Security and status

Personal learning project. Do not use production credentials or real respondent data when evaluating it. Any previously committed bot token must be revoked through BotFather; removing it from the current source alone does not invalidate it. The application has not been audited or validated for production use.
