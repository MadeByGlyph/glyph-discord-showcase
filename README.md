# Glyph Discord

Glyph Discord gives each server an on/off switch for welcomes and personal replies. The Vencord desktop plugin listens while Discord is open. A Discord bot posts in the channel where the event happened. Every server starts off.

## Welcome someone new

When Discord announces a new member, Glyph Discord picks one greeting from the phrase menu. Three come preloaded. **+ Name** inserts a display name without a ping. The preview shows how the greeting will read before anyone sees it in chat.

<img src="welcome.png" width="480" alt="Glyph Discord welcome settings with server switch and a sample greeting for River">

## Choose who gets a reply

Search the members Discord has loaded for a server, then add someone to **Friends** or **Blacklist**. Each person gets two sets of phrases, one for a join announcement and another for chat. Add or delete phrases in either set. An empty set stays silent.

Glyph Discord matches by Discord ID, so changing a nickname keeps the same rules. Lists carry across enabled servers. The blacklist controls replies only. Chat cooldowns limit repeated greetings.

<img src="friends.png" width="480" alt="Glyph Discord member search and separate join and chat controls for a fictional friend">

## Build status

The first desktop build compiled with Vencord and passed TypeScript checks. Six automated tests covered reply rules and a simulated bot request. A Chrome test used sample members and simulated Discord events to check the settings, saved changes and replies after a rename. Both screenshots come from that test.

Live delivery still needs a server test with an installed bot and channel permissions. Servers that suppress Discord’s new-member announcement won’t trigger welcomes.

[Glyph Discord source and setup · private access](https://github.com/MadeByGlyph/glyph-discord/tree/8033ad3)
