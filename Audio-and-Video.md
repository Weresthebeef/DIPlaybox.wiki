# Audio and video

BNK generally identifies Wwise audio-bank resources in this research context. Bank/header variants must be inspected; existing research also recognizes engine-specific DBNK wrappers. A BNK is not a video bank.

## Audio dependencies

An actor's dialogue/audio selection, bank registration/preload, event IDs, media files and game triggers all need to agree. Some media can be external to the bank. A bank present on disk does not prove it is requested, loaded or played.

Voice lines, spawn dialogue, weapon swings, impacts, music and special endings can use different paths. Use bank/event request evidence to distinguish a missing dependency from a missing trigger. Avoid replacing a whole shared sound bank to repair a single character without checking its other events.

## Video

`.bk2` is associated with Bink video. Verify the actual container signature before adding playback support. The supplied `.kb2` spelling has not been established from an inspected specimen and should not be treated as a confirmed alias.

Extraction, metadata viewing, media decoding and playback are separate features. DIPlaybox's current Lua/archive update does not implement a general audio/video player.
