# Glyph Discord

Glyph Discord now shuffles **Welcome**, **Friends** and **Blacklist** sayings. With three phrases, each gets a turn before the next round begins. The last phrase of one round can’t open the next when there are at least two choices.

The Vencord desktop plugin listens while Discord is open. A Discord bot posts in the channel that triggered the reply. Every server starts off. Enabled servers share the same lists and rotation progress.

## Welcome

Discord’s new-member announcement triggers a greeting. Use the dropdown to preview or delete a phrase. **+ Name** inserts the current display name without a ping.

<img src="welcome.png" width="480" alt="Glyph Discord Welcome panel showing three phrases on shuffle">

*Welcome starts with three phrases. The preview shows how the selected greeting reads for River.*

## Friends and Blacklist

Search loaded server members by name, username or ID. Glyph Discord remembers each selection by Discord ID through name changes. Each person gets separate join and chat rotations. The blacklist controls replies only.

<img src="friends.png" width="410" alt="Friends settings with separate three-phrase join and chat rotations"> <img src="blacklist.png" width="410" alt="Blacklist settings with a separate collection of join and chat replies">

*Friends and Blacklist each start new entries with three sayings for joins and three for chat. Add phrases to an existing list to expand it. Removing every phrase silences that trigger.*

Editing a list starts a fresh round for that list. Restarting the plugin resets all rounds. Chat cooldowns and duplicate events skip a turn without consuming a phrase.

## Verification

Glyph Discord passed eight automated tests, the Vencord desktop build and the TypeScript check. In Chrome, six simulated chat messages went through the plugin’s message handler. Both rounds used all three Blacklist replies once. The first reply of round two differed from the last reply of round one.

All three screenshots show the plugin panel in Chrome with fictional members, a simulated token status and a mock bot. Live delivery still needs a Discord server test. Welcomes require Discord’s built-in join announcements.

[Glyph Discord source and setup · private access](https://github.com/MadeByGlyph/glyph-discord/tree/e6a11fe4bea36070c4aebb2d6f491e3c076652b7)

## Credits

[Vendicated and the Vencord contributors](https://github.com/Vendicated/Vencord) provide the desktop plugin framework. [Discord](https://docs.discord.com/developers/resources/message) defines message events and the bot API. MadeByGlyph built Glyph Discord’s editor, member rules and phrase rotation.

The settings test uses [React and React DOM](https://github.com/react/react) from the React team and contributors, [esbuild](https://github.com/evanw/esbuild) by Evan Wallace and contributors, and [Playwright](https://github.com/microsoft/playwright) by Microsoft and contributors to run the panel in [Google Chrome](https://www.google.com/chrome/). The [Node.js contributors](https://github.com/nodejs/node) provide the runtime and test runner. Microsoft and the [TypeScript contributors](https://github.com/microsoft/TypeScript) provide the type checker.
