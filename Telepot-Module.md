> [Reference](Reference) ▸ **telepot**

## `telepot` module

<a id="telepot-Bot"/>
### `telepot.Bot`

*Subclass:* [`telepot.SpeakerBot`](#telepot-SpeakerBot)

This class is mostly a wrapper around Telegram Bot API methods, and is the most ancient part of telepot.

Most methods are straight mappings from **[Telegram Bot API](https://core.telegram.org/bots/api)**. No point to duplicate all the details here. I only give brief descriptions below, and encourage you to visit the underlying API's documentations. Full power of the Bot API can be exploited only by understanding the API itself.

**Bot(token)**

Use the token to specify the bot.

Examples:
```python
import telepot
bot = telepot.Bot('123456789:ABCdefGhIJKlmNoPQRsTUVwxyZ')
```

**getMe()**

Returns basic information about the bot in form of a [User](https://core.telegram.org/bots/api#user) object.

See: https://core.telegram.org/bots/api#getme

**sendMessage(chat_id, text, parse_mode=None, disable_web_page_preview=None, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

Send text messages.

See: https://core.telegram.org/bots/api#sendmessage

Examples:
```python
# Assuming you have got `chat_id` and `msg_id` from a previously received message by doing:
#     msg_id = msg['message_id']
#     chat_id = msg['from']['id']
# or
#     chat_id = msg['chat']['id']

bot.sendMessage(chat_id, 'A short sentence.')

bot.sendMessage(chat_id, 'I do not understand your last message.', reply_to_message_id=msg_id)

bot.sendMessage(chat_id, 'http://www.yahoo.com \n no web page preview', disable_web_page_preview=True)

# Markdown
bot.sendMessage(chat_id, '*bold text*\n_italic text_\n[link](http://www.google.com)', parse_mode='Markdown')

# HTML
bot.sendMessage(chat_id, '<i>italic</i> <code>inline fixed-width code</code>', parse_mode='HTML')

# Show a custom keyboard
show_keyboard = {'keyboard': [['Yes', 'No'], ['Maybe', 'Maybe not']]}
bot.sendMessage(chat_id, 'Here is a custom keyboard', reply_markup=show_keyboard)

# Hide custom keyboard
hide_keyboard = {'hide_keyboard': True}
bot.sendMessage(chat_id, 'Hiding it now.', reply_markup=hide_keyboard)

# Force reply
force_reply = {'force_reply': True}
bot.sendMessage(chat_id, 'Force reply', reply_markup=force_reply)

# `reply_markup` also accepts namedtuples
from telepot.namedtuple import ReplyKeyboardMarkup, ReplyKeyboardHide, ForceReply

bot.sendMessage(chat_id, 'Show keyboard', reply_markup=ReplyKeyboardMarkup(keyboard=[['Yes', 'No']]))

bot.sendMessage(chat_id, 'Hide keyboard', reply_markup=ReplyKeyboardHide())

bot.sendMessage(chat_id, 'Force reply', reply_markup=ForceReply())
```

**forwardMessage(chat_id, from_chat_id, message_id, disable_notification=None)**

Forward messages of any kind.

See: https://core.telegram.org/bots/api#forwardmessage

**sendPhoto(chat_id, photo, caption=None, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

Send photos.

**photo**: May be one of the following:
- a *string*, indicating a `file_id` on the server
- a *file* object, as obtained by `open()`
- a tuple of *(filename, file-like object)*
    - filename: Telegram servers require to know the extension. So, the *name* doesn't really matter, as long as the extension is correct.
    - file-like object: as obtained by `urllib2.urlopen()` (Python 2.7) or `urllib.request.urlopen()` (Python 3)

**This works the same way with other `sendZZZ()` methods.**

See: https://core.telegram.org/bots/api#sendphoto

Examples:
```python
# Uploading a file may take a while. Let user know you are doing something.
bot.sendChatAction(chat_id, 'upload_photo')

# Send a file that is stored locally.
result = bot.sendPhoto(chat_id, open('lighthouse.jpg', 'rb'))

# Send a file from the web. You have to supply a filename with a correct extension.
f = urllib2.urlopen('http://i.imgur.com/B1fzGoh.jpg')
result = bot.sendPhoto(chat_id, ('abc.jpg', f))

# Get `file_id` from the Message object returned.
file_id = result['photo'][0]['file_id']

# Use `file_id` to resend the same photo, with a caption this time.
bot.sendPhoto(chat_id, file_id, caption='This is a lighthouse')
```

**sendAudio(chat_id, audio, duration=None, performer=None, title=None, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

Send audio files, if you want Telegram clients to display them in the music player. Your audio must be in the .mp3 format. For sending voice messages, use `sendVoice()` instead. 

See: https://core.telegram.org/bots/api#sendaudio

Examples:
```python
# Uploading a file may take a while. Let user know you are doing something.
bot.sendChatAction(chat_id, 'upload_audio')

# Send an audio file that is stored locally.
# Parameter `performer` or `title` has to be set for Telegram to regard it as an audio.
# Otherwise, it will be treated as voice.
result = bot.sendAudio(chat_id, open('dgdg.mp3', 'rb'), title='Ringtone')

# Get `file_id` from the Message object returned.
file_id = result['audio']['file_id']

# Use `file_id` to resend the same audio file.
# Remember to include either `performer` or `title` (or both).
bot.sendAudio(chat_id, file_id, duration=6, performer='Ding Dong')
```

**sendDocument(chat_id, document, caption=None, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

Send general files.

See: https://core.telegram.org/bots/api#senddocument

Examples:
```python
bot.sendChatAction(chat_id, 'upload_document')
result = bot.sendDocument(chat_id, open('document.txt', 'rb'))

file_id = result['document']['file_id']
bot.sendDocument(chat_id, file_id)
```

**sendSticker(chat_id, sticker, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

Send .webp stickers.

See: https://core.telegram.org/bots/api#sendsticker

Examples:
```python
# I found .png files are also accepted. Other formats? You have to try it yourself.
result = bot.sendSticker(chat_id, open('gandhi.png', 'rb'))

file_id = result['sticker']['file_id']
bot.sendSticker(chat_id, file_id)
```

**sendVideo(chat_id, video, duration=None, width=None, height=None, caption=None, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

Send video files. Telegram clients support mp4 videos. Other formats may be sent using `sendDocument()`.

See: https://core.telegram.org/bots/api#sendvideo

Examples:
```python
bot.sendChatAction(chat_id, 'upload_video')

# Send a video file that is stored locally, with a caption.
result = bot.sendVideo(chat_id, open('hktraffic.mp4', 'rb'), caption='Hong Kong traffic')

file_id = result['video']['file_id']

# Use `file_id` to resend a video file, with a duration stated this time.
bot.sendVideo(chat_id, file_id, duration=5)
```

**sendVoice(chat_id, audio, duration=None, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

Send audio files, if you want Telegram clients to display the file as a playable voice message. For this to work, your audio must be in an .ogg file encoded with OPUS. Other formats may be sent using `sendAudio()` or `sendDocument()`.

See: https://core.telegram.org/bots/api#sendvoice

Examples:
```python
# Send a voice message that is stored locally.
result = bot.sendVoice(chat_id, open('example.ogg', 'rb'))

file_id = result['voice']['file_id']

# Use `file_id` to resend the voice message, with a duration stated this time.
bot.sendVoice(chat_id, file_id, duration=6)
```

**sendLocation(chat_id, latitude, longitude, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

Send point on the map.

See: https://core.telegram.org/bots/api#sendlocation

Examples:
```python
bot.sendChatAction(chat_id, 'find_location')
bot.sendLocation(chat_id, 22.33, 114.18)   # Hong Kong
bot.sendLocation(chat_id, 49.25, -123.1)   # Vancouver
bot.sendLocation(chat_id, -37.82, 144.97)  # Melbourne
```

**sendVenue(chat_id, latitude, longitude, title, address, foursquare_id=None, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

See: https://core.telegram.org/bots/api#sendvenue

**sendContact(chat_id, phone_number, first_name, last_name=None, disable_notification=None, reply_to_message_id=None, reply_markup=None)**

See: https://core.telegram.org/bots/api#sendcontact

**sendChatAction(chat_id, action)**

Tell the user that something is happening on the bot's side. The status is set for 5 seconds or less (when a message arrives from your bot, Telegram clients clear its typing status).

See: https://core.telegram.org/bots/api#sendchataction

Examples: Please refer to examples for `sendPhoto()`, `sendVideo()`, `sendDocument()`, etc.

**getUserProfilePhotos(user_id, offset=None, limit=None)**

Get a list of profile pictures for a user.

See: https://core.telegram.org/bots/api#getuserprofilephotos

**getFile(file_id)**

Get a [File](https://core.telegram.org/bots/api#file) object, usually as a prelude to downloading a file. If you just want to download a file, call `download_file()` instead.

See: https://core.telegram.org/bots/api#getfile

**kickChatMember(chat_id, user_id)**

See: https://core.telegram.org/bots/api#kickchatmember

**unbanChatMember(chat_id, user_id)**

See: https://core.telegram.org/bots/api#unbanchatmember

**answerCallbackQuery(callback_query_id, text=None, show_alert=None)**

See: https://core.telegram.org/bots/api#answercallbackquery

**editMessageText(msg_identifier, text, parse_mode=None, disable_web_page_preview=None, reply_markup=None)**

**msg_identifier** can be:
- a tuple of *(chat_id, message_id)*
- a tuple of *(inline_message_id)*
- a single value - *inline_message_id*

See: https://core.telegram.org/bots/api#editmessagetext

**editMessageCaption(msg_identifier, caption=None, reply_markup=None)**

**msg_identifier** can be:
- a tuple of *(chat_id, message_id)*
- a tuple of *(inline_message_id)*
- a single value - *inline_message_id*

See: https://core.telegram.org/bots/api#editmessagecaption

**editMessageReplyMarkup(msg_identifier, reply_markup=None)**

**msg_identifier** can be:
- a tuple of *(chat_id, message_id)*
- a tuple of *(inline_message_id)*
- a single value - *inline_message_id*

See: https://core.telegram.org/bots/api#editmessagereplymarkup

**answerInlineQuery(inline_query_id, results, cache_time=None, is_personal=None, next_offset=None)**

Send answers to an inline query. `results` is a list of [InlineQueryResult](https://core.telegram.org/bots/api#inlinequeryresult).

See: https://core.telegram.org/bots/api#answerinlinequery

**getUpdates(offset=None, limit=None, timeout=None)**

Receive incoming updates.

See: https://core.telegram.org/bots/api#getupdates

**setWebhook(url=None, certificate=None)**

Specify a url and receive incoming updates via an outgoing webhook. Optionally, you may upload your public key certificate with the `certificate` argument.

See: https://core.telegram.org/bots/api#setwebhook

Examples:
```python
# Webhook without a certificate
bot.setWebhook('https://www.domain.com/webhook')

# Webhook with a certificate
bot.setWebhook('https://www.domain.com/webhook', open('domain.cert', 'rb'))

# Cancel webhook
bot.setWebhook()
```

**download_file(file_id, dest)**

Download a file. `dest` can be a path (string) or a Python file object.

Examples:
```python
bot.download_file('ABcdEfGhijkLm_NopQRstuvxyZabcdEFgHIJ', 'save/to/path')

# If you open the file yourself, you are responsible for closing it.
with open('save/to/path', 'wb') as f:
    bot.download_file('ABcdEfGhijkLm_NopQRstuvxyZabcdEFgHIJ', f)
```

**message_loop(callback=None, relax=0.1, timeout=20, source=None, ordered=True, maxhold=3, run_forever=False)**

Spawn a thread to constantly check for updates. Apply `callback` to every message received. `callback` may be:

- a *function* that takes one argument, the message.
- a *dict* in the form: `{'chat': f1, 'callback_query': f2, 'inline_query': f3, 'chosen_inline_result': f4}`, where `f1`, `f2`, `f3`, `f4` are functions that take one argument, the message. Which function gets called is determined by the flavor of a message. You don't have to include all flavors in the dict, only the ones you need.
- `None` (default), in which case you have to define some instance methods for the bot to be used as callbacks. You have two options:
    - implement the bot's `handle(msg)` method.
    - implement one or more of `on_chat_message(msg)`, `on_inline_query(msg)`, and `on_chosen_inline_result(msg)`. Which gets called is determined by the flavor of a message.

If `source` is `None` (default), `getUpdates()` is used to obtain updates from Telegram servers. If `source` is a synchronized queue (`Queue.Queue` in Python 2.7 or `queue.Queue` in Python 3), updates are obtained from the queue. In normal scenarios, a web application implementing a webhook dumps updates into the queue, while the bot pulls updates from it. 

Parameters:
- callback (function): a function, a dict, or `None`, as described above.
- relax (float): seconds between each `getUpdates()`. Applies only when `source` is `None`.
- timeout (integer): timeout supplied to `getUpdates()`, controlling how long to poll. Applies only when `source` is `None`.
- source (Queue): source of updates
    - If `None`, use `getUpdates()` to obtain updates from Telegram servers.
    - If a `Queue` (`Queue.Queue` in Python 2.7 or `queue.Queue` in Python 3), updates are pulled from the queue.
    - Acceptable contents in queue:
        - `str`, `unicode` (Python 2.7), or `bytes` (Python 3, decoded using UTF-8) representing a JSON-serialized Update object.
        - `dict` representing an Update object.
- ordered (boolean): applied only when `source` is a `Queue`
    - If `True`, ensure in-order delivery of updates to `callback` (i.e. updates with a smaller `update_id` always come before those with a larger `update_id`). 
    - If `False`, no re-ordering is done. `callback` is applied to messages as soon as they are pulled from queue.
- maxhold (float): applied only when `source` is a `Queue` and `ordered` is `True`
    - the maximum number of seconds an update is held waiting for a not-yet-arrived smaller `update_id`. When this number of seconds is up, the update is delivered to `callback` even if some smaller `update_id`s have not yet arrived. If those smaller `update_id`s arrive at some later time, they are discarded.
- run_forever (boolean): append an infinite loop at the end and never returns. Useful as the very last line in a program.

Note:
- `relax` and `timeout` are relevant *only if you use `getUpdates()`*
- `source`, `ordered`, and `maxhold` are relevant *only if you use webhook*

-----

<a id="telepot-SpeakerBot"/>
### `telepot.SpeakerBot`

*Superclass:* [`telepot.Bot`](#telepot-Bot)  
*Subclass:* [`telepot.DelegatorBot`](#telepot-DelegatorBot)

Exposes a `Microphone` and lets you create `Listener`s who listen to that microphone. You don't have to deal with this class directly, if `DelegateBot` satisfies your needs.

**SpeakerBot(token)**

**mic**

A `Microphone` object. Used to broadcast messages to listeners obtained by `create_listener()`.

**create_listener()**

Returns a `Listener` object that listens to the `mic`.

-----

<a id="telepot-DelegatorBot"/>
### `telepot.DelegatorBot`

*Superclass:* [`telepot.SpeakerBot`](#telepot-SpeakerBot)

Can spawn delegates according to *delegation patterns* specified in the constructor.

**DelegatorBot(token, delegation_patterns)**

Parameters:

- **token**: the bot's token
- **delegation_patterns**: a list of *(seed_calculating_function, delegate_producing_function)* tuples

*seed_calculating_function* is a function that takes one argument - the message being processed - and returns a *seed*. The seed determines whether the following *delegate_producing_function* is called.

- If the seed is a *hashable* (e.g. number, string, tuple), the bot looks for a *delegate* associated with the seed.
  - If such a delegate exists and is alive, it is assumed that the message will be picked up by the delegate. The bot does nothing.
  - If no delegate exists or that delegate is no longer alive, the bot spawns a new delegate by calling *delegate_producing_function* and associates the new delegate with the seed.

- If the seed is a *non-hashable* (e.g. list), the bot always spawns a new delegate by calling *delegate_producing_function*. No seed-delegate association occurs.

- If the seed is `None`, nothing is done.

**In essence, only one delegate is running for a given seed, if that seed is a hashable.**

*delegate_producing_function* is a function that takes one argument - a tuple of *(bot, message, seed)* - and returns a *delegate*. A delegate can be one of the following:

- an object that has a `start()` and `is_alive()` method. Therefore, a `threading.Thread` object is a natural delegate. Once the `object` is obtained, `object.start()` is called.
- a `function`, in which case it is wrapped by a `Thread(target=function)` and started.
- a tuple of `(function, args, kwargs)`, in which case it is wrapped by a `Thread(target=function, args=args, kwargs=kwargs)` and started.

All *seed_calculating_functions* are evaluated in order. One message may cause multiple delegates to be spawned.

This class implements the above logic in its `handle` method. Once you supply a list of *(seed_calculating_function, delegate_producing_function)* pairs to the constructor and invoke `message_loop()`, the above logic will be executed for every message received.

The power of delegation is most easily exploited when used in combination with the `telepot.delegate` module (which contains a number of ready-made *seed_calculating_functions* and *delegate_producing_functions*) and the `ChatHandler` class (which provides a connection-like interface to deal with individual chats).

Here is a bot that counts how many messages it has received in a chat. If no message is received after 10 seconds, it starts over. The counting is done *per chat* - that's the important point.

```python
import sys
import telepot
from telepot.delegate import per_chat_id, create_open

class MessageCounter(telepot.helper.ChatHandler):
    def __init__(self, seed_tuple, timeout):
        super(MessageCounter, self).__init__(seed_tuple, timeout)
        self._count = 0

    def on_message(self, msg):
        self._count += 1
        self.sender.sendMessage(self._count)

TOKEN = sys.argv[1]  # get token from command-line

bot = telepot.DelegatorBot(TOKEN, [
    (per_chat_id(), create_open(MessageCounter, timeout=10)),
])
bot.message_loop(run_forever=True)
```

Thanks to **[Tornado](http://www.tornadoweb.org/)** for inspiration.

-----

### Functions in `telepot` module

**flavor(msg)**

Returns the flavor of a message, one of `chat`, `callback_query`, `inline_query`, `chosen_inline_result`.

**glance(msg, flavor='chat', long=False)**

Extracts "headline" information about a message.

When `flavor` is `chat`:
- returns a tuple of *(content_type, chat_type, msg['chat']['id'])*.
- if `long` is `True`, returns a tuple of *(content_type, chat_type, msg['chat']['id'], msg['date'], msg['message_id'])*.

*content_type* can be one of: `text`, `audio`, `document`, `photo`, `sticker`, `video`, `voice`, `contact`, `location`, `venue`, `new_chat_member`, `left_chat_member`, `new_chat_title`, `new_chat_photo`, `delete_chat_photo`, `group_chat_created`, `supergroup_chat_created`, `channel_chat_created`, `migrate_to_chat_id`, `migrate_from_chat_id`, `pinned_message`.

*chat_type* can be one of: `private`, `group`, `supergroup`, or `channel`.

When `flavor` is `callback_query`:
- returns a tuple of *(msg['id'], msg['from']['id'], msg['data'])*.
- parameter `long` has no effect in this case

When `flavor` is `inline_query`:
- returns a tuple of *(msg['id'], msg['from']['id'], msg['query'])*.
- if `long` is `True`, returns a tuple of *(msg['id'], msg['from']['id'], msg['query'], msg['offset'])*.

When `flavor` is `chosen_inline_result`:
- returns a tuple of *(msg['result_id'], msg['from']['id'], msg['query'])*
- parameter `long` has no effect in this case

Examples:

```python
import telepot

# Suppose `msg` is a message previously received.

flavor = telepot.flavor(msg)

if flavor == 'chat':
    content_type, chat_type, chat_id = telepot.glance(msg)
    content_type, chat_type, chat_id, msg_date, msg_id = telepot.glance(msg, long=True)

    # Do you stuff according to `content_type`

elif flavor == 'callback_query':
    query_id, from_id, query_data = telepot.glance(msg, flavor='callback_query')
    print ('Callback query:', query_id, from_id, query_data)

elif flavor == 'inline_query':
    query_id, from_id, query_string = telepot.glance(msg, flavor='inline_query')
    query_id, from_id, query_string, offset = telepot.glance(msg, flavor='inline_query', long=True)

    # bot.answerInlineQuery(...)

elif flavor == 'chosen_inline_result':
    result_id, from_id, query_string = telepot.glance(msg, flavor='chosen_inline_result')

    # remember the chosen result, hopefully do better next time
```

**flance(msg, long=False)**

A combination of `flavor()` and `glance()`, it returns a tuple of two elements: *(flavor of message, tuple as returned by `glance()` of the same message)*. The `long` parameter is passed to `glance()`, controlling how much info is extracted.

**flavor_router(routing_table)**

Returns a *function* that takes one argument (a message), and depending on the flavor, routes that message to another function according to the *routing_table*.

The *routing_table* is a dict of the form: `{'chat': f1, 'callback_query': f2, 'inline_query': f3, 'chosen_inline_result': f4}`, where `f1`, `f2`, `f3`, `f4` are functions that take one argument (the message). You don't have to include all flavors in the dict, only the ones you need.

**message_identifier(msg)**

If `msg` is a `chat` message, returns a tuple `(msg['chat']['id'], msg['message_id'])`.

if `msg` is a `choson_inline_result`, returns `msg['inline_message_id']`.

The returned value can be used in methods `editMessage*()` and `Editor`'s constructor to facilitate message editing.
