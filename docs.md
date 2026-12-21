# AxelChat API

Use HTTP to query or control AxelChat and WebSocket to receive live updates. Legacy integrations can also read files from the output directory.

## HTTP requests

The default base URL is `http://127.0.0.1:8356`. Use the port shown in **Settings → For developers** if it differs.

| Method | Path | Result |
| --- | --- | --- |
| GET | `/api/v1/app` | Application name and version, e.g. `{"app":{"name":"AxelChat","version":"0.50.1"}}` |
| GET | `/api/v1/state` | Connection states and viewer counts, as in `STATES_CHANGED.data` below |
| GET | `/api/v1/messages?count=100` | Array of up to 100 recent messages. The default is 30. A non-integer or non-positive count returns `400`. |
| GET | `/api/v1/selected-messages` | Array of currently selected messages |
| GET | `/api/v1/set-visibility?main=0` | Hide the main window. Use `main=1` to show it. |
| GET | `/api/v1/chat/main/message/<messageId>` | Show and highlight a message in the main chat |
| GET | `/api/v1/chat/clear` | Clear the chat (since 0.40.5) |
| POST | `/api/v1/receive-events` | Add, edit or delete messages in AxelChat |

### Navigate to a message

Both `GET /chat/main/message/<messageId>` and `GET /api/v1/chat/main/message/<messageId>` accept the message `id` returned by AxelChat. Currently the only chat ID is `main`. Percent-encode the UTF-8 ID as a single path segment. For example, use `http://127.0.0.1:8356/chat/main/message/demo%2F1` for `demo/1`.

AxelChat restores the main window from the tray or minimized state, scrolls to the message and flashes its background for three seconds. An empty `200` response means the request was accepted. If the message is hidden, deleted or missing from history, the window and scroll position stay unchanged. An unknown chat or invalid message path returns `404`. An unsupported method returns `405`.

Use HTTP from browsers and scripts. AxelChat handles `axelchat://chat/main/message/…` internally for message links. It does not register a system-wide URL handler or expose arbitrary API commands through this scheme.

### Receive events

Send JSON to `POST /api/v1/receive-events` as an array of message objects (since 0.44.0) or a single object (since 0.48.1). This adds messages to AxelChat locally. It does not publish them to the source platform.

* AxelChat generates missing IDs. Supply a unique message `id` to reference it later. AxelChat derives the returned `author.id` from the platform and author information. Use `author.page` for the profile URL on input and `author.pageUrl` on output.
* Set `author.serviceId` to a [known platform ID](#list-of-known-axelchat-platform-ids). Unrecognized IDs map to `unknown`. You can provide an icon URL in `author.serviceBadge`.
* A duplicate message ID is normally ignored. To edit an existing message, send the same ID with `"edited": true` and the replacement `contents`. A nonempty `link` also updates the original message link. To delete it, send the ID with `"markedAsDeleted": true` (editing and deletion since 0.47.6).
* The response groups message IDs by outcome. A deletion can appear in `updatedMessages` if AxelChat marks the message as deleted, or in `removedMessages` if it removes it from storage. The latter can also include messages evicted from history.
* For a reply, include the optional `reply` object described [below](#message-content-and-replies).

This request adds two messages.

```JSON
[
    {
        "id": "demo/1",
        "contents": [
            {
                "data": {
                    "text": "Simple message"
                },
                "type": "text"
            }
        ]
    },
    {
        "author": {
            "id": "goose-15",
            "name": "Goose Doe",
            "serviceId": "twitch",
            "visible": {
                "private": true,
                "public": true
            },
            "color": "#FF3FEF",
            "customBackgroundColor": "#99D9FF",
            "avatar": "https://img.icons8.com/?size=100&id=CqciCrEqfguR&format=png&color=000000",
            "page": "https://en.wikipedia.org/wiki/Goose",
            "serviceBadge": "https://img.icons8.com/?size=100&id=3XZiNbyjUeNL&format=png&color=000000",
            "leftBadges": [
                "https://img.icons8.com/?size=100&id=0WWwdtiSb6xB&format=png&color=000000",
                "https://img.icons8.com/?size=100&id=81210&format=png&color=000000"
            ],
            "leftTags": [
                {
                    "text": "GOOSE",
                    "backgroundColor": "#990026",
                    "textColor": "#FFFFFF"
                }
            ],
            "rightBadges": [
                "https://img.icons8.com/?size=100&id=101716&format=png&color=000000",
                "https://img.icons8.com/?size=100&id=120346&format=png&color=000000"
            ],
            "rightTags": [
                {
                    "text": "STREAMER",
                    "backgroundColor": "#9900E4",
                    "textColor": "#FFFFFF"
                }
            ]
        },
        "id": "demo/2",
        "eventType": "Message",
        "edited": false,
        "deletedOnPlatform": false,
        "markedAsDeleted": false,
        "customAuthorAvatarUrl": "",
        "customAuthorName": "",
        "mentionedYouAs": "",
        "publishedAt": "2025-12-27T12:13:47.266",
        "receivedAt": "2025-12-27T12:43:48.145",
        "visible": {
            "private": true,
            "public": true
        },
        "reply": {
            "name": "Bob the Beaver",
            "text": "Hi, I finished the dam!",
            "userId": "twitch_CnjakAS7jHAJch23",
            "messageId": "twitch_CnjakAS7jHAJch23_VAM87NAI1ni92nmVA6289Bajh"
        },
        "bodyStyle": {
            "backgroundColor": "#0000FF",
            "borderColor": "#00FF00",
            "sideLineColor": "#FF0000"
        },
        "contents": [
            {
                "data": {
                    "text": "Hi, Bob the Beaver! I'm Goose Doe\n"
                },
                "style": {
                    "font-weight": "bold"
                },
                "type": "text"
            },
            {
                "data": {
                    "text": "This is my friend, Duckinson Duck: "
                },
                "style": {
                    "font-style": "italic"
                },
                "type": "text"
            },
            {
                "data": {
                    "url": "https://img.icons8.com/?size=100&id=BO1UW1ckftwU&format=png&color=000000"
                },
                "type": "image"
            },
            {
                "data": {
                    "text": "\nI found his photo "
                },
                "type": "text"
            },
            {
                "data": {
                    "text": "here",
                    "url": "https://icons8.com/icons/set/duck"
                },
                "style": {
                    "font-style": "italic",
                    "text-decoration": "none"
                },
                "type": "hyperlink"
            },
            {
                "data": {
                    "text": "\nAnd this is arbitrary HTML content:\n"
                },
                "type": "text"
            },
            {
                "data": {
                    "html": "This is another friend of mine, Platy Platypus:<br><img src=\"https://img.icons8.com/?size=100&id=Ssxi5U7QWAK4&format=png&color=000000\">"
                },
                "type": "html"
            }
        ]
    }
]
```

If both IDs are new and no messages are evicted, the response looks like this.

```JSON
{
    "addedMessages": [
        "demo/1",
        "demo/2"
    ],
    "ignoredMessages": [],
    "removedMessages": [],
    "updatedMessages": []
}
```

The `ignoredMessages` field was added in version 0.48.1.

To delete the second message, send the following request body.

```JSON
[
    {
        "id": "demo/2",
        "markedAsDeleted": true
    }
]
```

### Message content and replies

HTTP message arrays and WebSocket `data.messages` use the same message format. `contents` holds the message body. Render the reply and the `edited` indicator separately. `contentsAsPlainText` provides a text representation. A message may also include a platform `link`, `truncated`, `multiline`, `raw` and `rawType`. Check `visible.public` for widgets and `visible.private` for the desktop chat.

* Text and hyperlink items support `style["text-decoration"]`. Use `"underline"` or `"none"`, or omit the property to keep the default.
* Resolve root-relative avatar, badge and image URLs such as `/resources?path=…` and `/media?url=…&sig=…` against the AxelChat HTTP server. Keep the query string intact. For images and HTML, `style` can also include `--image-scale` and `--image-brightness`.
* `reply` (since 0.47.6) is `null` when there is no reply. On input, supply any available `name`, `userId`, `messageId` and `contents`. The quoted `contents` use the same item format as the message body. AxelChat falls back to `text` when there are no usable items.
* On output, AxelChat adds `user` (or `null`), a styled `preview` array limited to 100 characters and a navigation `url`. Use `preview` when present, even if it is empty. For older versions, fall back to `contents` or `text`. AxelChat computes `preview` and `url` itself.

This example shows selected fields of `reply` for an available message with ID `demo/1`.

```JSON
{
    "name": "Bob",
    "userId": null,
    "user": null,
    "messageId": "demo/1",
    "text": "Simple message",
    "contents": [{"type": "text", "data": {"text": "Simple message"}}],
    "preview": [{"type": "text", "data": {"text": "Simple message"}}],
    "url": "/chat/main/message/demo%2F1"
}
```

In a widget served by AxelChat, call `fetch(reply.url)` when the user clicks ➦. The path is already encoded. If `reply.url` is missing or null, show the arrow without a link. A separate WebSocket URL does not change the HTTP origin used by `fetch`.

## WebSocket

Connect to the WebSocket URL under **Settings → For developers** (usually `ws://127.0.0.1:8356`). Since 0.47.6, clients can start reading immediately without sending a `HELLO` message.

Each text message contains a JSON object with `type` and `data`. On connection, AxelChat sends `HELLO`, `SETTINGS_UPDATED`, `STATES_CHANGED` and `MESSAGES_SELECTED` in that order. If history is available, `NEW_MESSAGES_RECEIVED` follows with up to 30 recent messages. Use message IDs to avoid duplicates after reconnecting.

### `HELLO`

```JSON
{
    "type": "HELLO",
    "data": {
        "app": {"name": "AxelChat", "version": "0.50.1", "locale": "en-US"},
        "client": {"address": "127.0.0.1", "port": 54321, "local": true},
        "services": [
            {
                "type_id": "youtube",
                "instance_id": "youtube_2",
                "name": "YouTube",
                "icon": "/resources?path=qrc:/resources/images/youtube-icon.svg"
            }
        ]
    }
}
```

`client` describes the connecting client. Local clients may also have `pid`, `executablePath` and `executableVersion`. `services` lists configured connections. Multiple connections can share a platform `type_id`. Use `instance_id` to identify each connection.

Before 0.47.6, `HELLO.data` used `app_name`, `app_version` and `client_uuid` instead of the current `app` and `client` objects.

### `STATES_CHANGED`

`GET /api/v1/state` returns the inner `data` object directly. The `connection_state` values are `not_connected`, `connecting`, `waiting_for_live` and `connected`. A count of `-1` means the count is unknown.

```JSON
{
    "type": "STATES_CHANGED",
    "data": {
        "services": [
            {
                "type_id": "youtube",
                "instance_id": "youtube_2",
                "connection_state": "connected",
                "enabled": true,
                "icon": "/resources?path=qrc:/resources/images/youtube-icon.svg",
                "viewers": 11,
                "viewersCounterEnabled": true,
                "followers": -1
            }
        ],
        "viewers": 11
    }
}
```

### Message events

The following events share the `data.messages` array. This example shows a subset of the fields.

```JSON
{
    "type": "NEW_MESSAGES_RECEIVED",
    "data": {
        "messages": [
            {
                "id": "demo/1",
                "author": {"id": "youtube_123", "name": "Bob", "serviceId": "youtube"},
                "contents": [{"type": "text", "data": {"text": "Simple message"}}],
                "contentsAsPlainText": "Simple message",
                "edited": false,
                "markedAsDeleted": false,
                "deletedOnPlatform": false,
                "truncated": false,
                "visible": {"private": true, "public": true},
                "reply": null
            }
        ]
    }
}
```

| Type | How to handle it |
| --- | --- |
| `NEW_MESSAGES_RECEIVED` | Add the messages to the chat. |
| `MESSAGES_CHANGED` | Update existing messages by `id`. Check `markedAsDeleted` for messages retained after deletion. |
| `MESSAGES_REMOVED` | Remove the listed messages by `id`. Each entry is a message object. |
| `MESSAGES_SELECTED` | Replace the current selection with this list. An empty array clears the selection. |
| `CLEAR_MESSAGES` | Clear the chat. This event has `data: null`. |

### Other server events

* `USER_UPDATED` contains the updated user in `data.user`.
* `SETTINGS_UPDATED` contains `data.settings.locale`, `data.settings.chat` and `data.settings.widgets`. The widget message setting `hideTimeout` is in milliseconds. Zero disables automatic hiding.
* `NEED_RELOAD` asks a widget to reload. Its `data` is `null`.
* `SERVER_ALIVE` (since 0.47.6) is sent every five seconds with `data: null`, alongside a WebSocket ping. Clients can also send `{"type":"PING"}` to receive `{"type":"PONG","data":null}`.

### Open user information

To open a user's details in AxelChat, send the `author.id` from a received message.

```JSON
{
    "type": "SHOW_USER_INFO_REQUESTED",
    "data": {"userId": "youtube_123"}
}
```

### Notification of changes

Ignore unrecognized fields and event types so that your client can work with newer versions of AxelChat.

## Output to files

File output is a legacy integration option. Enable **Settings → Output to files → Enable Output to ini-file** and monitor the configured directory for changes. The application writes overall state to `state.ini` and connection state to `services/<instance_id>/state.ini`.

## List of known AxelChat platform IDs

AxelChat 0.50.1 recognizes the following `author.serviceId` values. This list includes internal IDs such as `software`, `mcp` and `unknown`. To discover the connections configured in a running instance, read `services[].type_id` from `GET /api/v1/state`.

```JSON
[
    "beam", "bigolive", "bilibili", "blazestream", "boosty", "casta",
    "chzzk", "discord", "donatehelper", "donatepayeu", "donatepayru", "donatestream",
    "donatex", "donationalerts", "donatty", "facebook", "fc2", "goodgame",
    "gosh", "huyalive", "ihaqdonate", "instagram", "kick", "livacha",
    "loco", "mcp", "memealerts", "mixcloud", "nekolive", "niconico",
    "nimotv", "obs", "odysee", "ok", "parti", "patreon",
    "picarto", "piczel", "prime", "rumble", "rutube", "software",
    "soop", "starvios", "steam", "streamelements", "streamlabs", "streamspace",
    "tach", "telegram", "tiktok", "twitch", "unknown",
    "vaughnlive", "velora", "vkvideo", "vkvideolive", "vpzone", "wtv",
    "xcom", "youtube", "youtubeshorts"
]
```
