# telepot 8.0 reference

I am in the process of updating documentations. **Those on this page are not 100% up-to-date.** Long-time users should be able to discern the additions by looking at **[changelog](https://github.com/nickoala/telepot/blob/master/CHANGELOG.md)**. **For newcomers, all stuff on this page still applies**, although discussions on new features are lacking. Expect complete documentations in coming days.

----------------------------

**[telepot](#telepot)**
- [Bot](#telepot-Bot)
- [SpeakerBot](#telepot-SpeakerBot)
- [DelegatorBot](#telepot-DelegatorBot)
- [Functions](#telepot-functions)

**[telepot.namedtuple](#telepot-namedtuple)**
- [Convert dictionary to namedtuple](#telepot-namedtuple-convert)
- [Create namedtuples from scratch](#telepot-namedtuple-construct)

**[telepot.helper](#telepot-helper)**
- [Microphone](#telepot-helper-Microphone)
- [Listener](#telepot-helper-Listener)
- [Sender](#telepot-helper-Sender)
- [Administrator](#telepot-helper-Administrator)
- [Editor](#telepot-helper-Editor)
- [Answerer](#telepot-helper-Answerer)
- [Router](#telepot-helper-Router)
- [DefaultRouterMixin](#telepot-helper-DefaultRouterMixin)
- [ListenerContext](#telepot-helper-ListenerContext)
- [ChatContext](#telepot-helper-ChatContext)
- [UserContext](#telepot-helper-UserContext)
- [Monitor](#telepot-helper-Monitor)
- [ChatHandler](#telepot-helper-ChatHandler)
- [UserHandler](#telepot-helper-UserHandler)
- [InlineUserHandler](#telepot-helper-InlineUserHandler)
- [@openable](#telepot-helper-openable)

**[telepot.delegate](#telepot-delegate)**
- [per_chat_id](#telepot-delegate-per-chat-id)
- [per_chat_id_in](#telepot-delegate-per-chat-id-in)
- [per_chat_id_except](#telepot-delegate-per-chat-id-except)
- [per_from_id](#telepot-delegate-per-from-id)
- [per_from_id_in](#telepot-delegate-per-from-id-in)
- [per_from_id_except](#telepot-delegate-per-from-id-except)
- [per_inline_from_id](#telepot-delegate-per-inline-from-id)
- [per_inline_from_id_in](#telepot-delegate-per-inline-from-id-in)
- [per_inline_from_id_except](#telepot-delegate-per-inline-from-id-except)
- [per_application](#telepot-delegate-per-application)
- [per_message](#telepot-delegate-per-message)
- [call](#telepot-delegate-call)
- [create_run](#telepot-delegate-create-run)
- [create_open](#telepot-delegate-create-open)

**[telepot.routing](#telepot-routing)**
- [by_content_type](#telepot-routing-by-content-type)
- [by_command](#telepot-routing-by-command)
- [by_chat_command](#telepot-routing-by-chat-command)
- [by_text](#telepot-routing-by-text)
- [by_data](#telepot-routing-by-data)
- [by_regex](#telepot-routing-by-regex)
- [process_key](#telepot-routing-process-key)
- [lower_key](#telepot-routing-lower-key)
- [upper_key](#telepot-routing-upper-key)
- [make_routing_table](#telepot-routing-make-routing-table)
- [make_content_type_routing_table](#telepot-routing-make-content-type-routing-table)

**[telepot.exception](#telepot-exception)**
- [TelepotException](#telepot-exception-TelepotException)
- [BadHTTPResponse](#telepot-exception-BadHTTPResponse)
- [TelegramError](#telepot-exception-TelegramError)

**[telepot.async](#telepot-async)** (Python 3.5+)
- [Bot](#telepot-async-Bot)
- [SpeakerBot](#telepot-async-SpeakerBot)
- [DelegatorBot](#telepot-async-DelegatorBot)
- [Functions](#telepot-async-functions)

**[telepot.async.helper](#telepot-async-helper)** (Python 3.5+)
- [Microphone](#telepot-async-helper-Microphone)
- [Listener](#telepot-async-helper-Listener)
- [Answerer](#telepot-async-helper-Answerer)
- [Router](#telepot-async-helper-Router)
- [DefaultRouterMixin](#telepot-async-helper-DefaultRouterMixin)
- [Monitor](#telepot-async-helper-Monitor)
- [ChatHandler](#telepot-async-helper-ChatHandler)
- [UserHandler](#telepot-async-helper-UserHandler)
- [InlineUserHandler](#telepot-async-helper-InlineUserHandler)
- [@openable](#telepot-async-helper-openable)

**[telepot.async.delegate](#telepot-async-delegate)** (Python 3.5+)
- [per_chat_id](#telepot-async-delegate-per-chat-id)
- [per_chat_id_in](#telepot-async-delegate-per-chat-id-in)
- [per_chat_id_except](#telepot-async-delegate-per-chat-id-except)
- [per_from_id](#telepot-async-delegate-per-from-id)
- [per_from_id_in](#telepot-async-delegate-per-from-id-in)
- [per_from_id_except](#telepot-async-delegate-per-from-id-except)
- [per_inline_from_id](#telepot-async-delegate-per-inline-from-id)
- [per_inline_from_id_in](#telepot-async-delegate-per-inline-from-id-in)
- [per_inline_from_id_except](#telepot-async-delegate-per-inline-from-id-except)
- [per_application](#telepot-async-delegate-per-application)
- [per_message](#telepot-async-delegate-per-message)
- [call](#telepot-async-delegate-call)
- [create_run](#telepot-async-delegate-create-run)
- [create_open](#telepot-async-delegate-create-open)

**[telepot.async.routing](#telepot-async-routing)** (Python 3.5+)
