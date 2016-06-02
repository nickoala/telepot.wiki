## telepot - Python framework for Telegram Bot API

I am in the process of updating documentations. **Those on this page are not 100% up-to-date.** Long-time users should be able to discern the additions by looking at **[changelog](https://github.com/nickoala/telepot/blob/master/CHANGELOG.md)**. **For newcomers, all stuff on this page still applies**, although discussions on new features are lacking. Expect complete documentations in coming days.

### Recent changes

**8.1 (2016-05-26)**

- Added flavor `edited_chat` and handler function `on_edited_chat_message`
- New Bot API methods: `getChat`, `leaveChat`, `getChatAdministrators`, `getChatMember`, and `getChatMembersCount`
- Added namedtuple `ChatMember` and other new fields
- No longer dependent on `requests`. Use `urllib3` throughout (traditional version).
- Start adding docstring and using Sphinx to generate documentations.

**8.0 (2016-05-13)**

- Added HTTP connection pooling (for both traditional and async version). Bot API requests are much speedier.
- Most requests are now done with `urllib3`, moving away from `requests`.
- Added module `telepot.routing` and `telepot.async.routing` to provide common key functions and routing tables for `Router` to use.
- Removed method `set_key_function` and `set_routing_table` from `Router`. Access instance variable `key_function` and `routing_table` instead.
- Added function `telepot.message_identifier` to extract message identifier for editing messages.
- Added helper class `Editor` to ease editing messages.
- `ChatHandler`, by default, also captures `callback_query` from the same user.
- Added `InlineUserHandler` to capture only inline-related messages.
- Async version uses `async`/`await`, stops supporting Python 3.4, works on Python 3.5+ from now on.

**[Go to full changelog »](https://github.com/nickoala/telepot/blob/master/CHANGELOG.md)**

------