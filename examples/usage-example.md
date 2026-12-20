# Usage example

The package name is `py_spam_hunter_client`. Checks go through
`SyncSpamHunterClient` or `AsyncSpamHunterClient`. Each request is a list of
`Message` objects; `check` returns a list of `CheckedMessage` objects.

## Synchronous

```python
from py_spam_hunter_client import Message, SyncSpamHunterClient

spam_hunter = SyncSpamHunterClient("Your API key")

checked_messages = spam_hunter.check(
    [
        Message(
            "Who wants to make money? PM ME!",
            ["Hey, everybody.", "Did you like the movie?"],
            "en",
        ),
        Message(
            "Кто хочет заработать? В ЛС!",
            ["Привет всем.", "Тебе понравился фильм?"],
            "ru",
        ),
    ]
)

for checked_message in checked_messages:
    print(checked_message.get_id(), checked_message.get_spam_probability())
```

## Asynchronous

```python
import asyncio

from py_spam_hunter_client import AsyncSpamHunterClient, Message


async def check_messages():
    spam_hunter = AsyncSpamHunterClient("Your API key")

    checked_messages = await spam_hunter.check(
        [
            Message(
                "Who wants to make money? PM ME!",
                ["Hey, everybody.", "Did you like the movie?"],
                "en",
            ),
            Message(
                "Кто хочет заработать? В ЛС!",
                ["Привет всем.", "Тебе понравился фильм?"],
                "ru",
            ),
        ]
    )

    for checked_message in checked_messages:
        print(checked_message.get_id(), checked_message.get_spam_probability())


asyncio.run(check_messages())
```

`Message` requires `text` and `contexts`. `language` is optional; if it is
omitted, the client detects it. A failed request raises `CheckException`.
