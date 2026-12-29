## [2.11.1](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.11.0...v2.11.1) (2026-12-29)


### Bug Fixes

* **deps:** accept i18next 26 as a peer dependency ([7b81a99](https://github.com/WentTheFox/DiscordBotFramework/commit/7b81a990fede30abab9ea719cd59bbfef771bea5))

# [2.11.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.10.7...v2.11.0) (2026-11-26)


### Features

* **logger:** collapse repeated Discord webhook log messages into one embed with a count ([6b6990b](https://github.com/WentTheFox/DiscordBotFramework/commit/6b6990b6b73c0edc51dbb67cfb5d3374e2ae669d))

## [2.10.7](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.10.6...v2.10.7) (2026-10-14)


### Bug Fixes

* read deployed commit from .git-deploy-commit and log webhook failure bodies ([d3abb6f](https://github.com/WentTheFox/DiscordBotFramework/commit/d3abb6f8d739ce77d20a0d820057d595d0dcc487))

## [2.10.6](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.10.5...v2.10.6) (2026-09-30)


### Bug Fixes

* **webhook:** let createWebhookOnlyClient set client.user from applicationId ([4e41bb0](https://github.com/WentTheFox/DiscordBotFramework/commit/4e41bb0ead79f599a9d3511aac5c0ab85627279a))

## [2.10.5](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.10.4...v2.10.5) (2026-09-29)


### Bug Fixes

* **webhook:** don't retry the initial interaction response ([5f7ca47](https://github.com/WentTheFox/DiscordBotFramework/commit/5f7ca47e8abb279739b0c027d616783cbd7b4086))

## [2.10.4](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.10.3...v2.10.4) (2026-09-28)


### Bug Fixes

* **interactions:** warn once on a Discord 5xx to the interaction callback ([49601c6](https://github.com/WentTheFox/DiscordBotFramework/commit/49601c661ff399c8ced5aea0ca0a90de9a0b697f))

## [2.10.3](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.10.2...v2.10.3) (2026-09-25)


### Bug Fixes

* **commands:** rethrow registrar failures instead of exiting the process ([75bd62b](https://github.com/WentTheFox/DiscordBotFramework/commit/75bd62b126e772fd14ee730472cbb303a77b39a7))

## [2.10.2](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.10.1...v2.10.2) (2026-09-25)


### Bug Fixes

* **webhook:** don't crash on message context menus targeting a poll ([6e206d1](https://github.com/WentTheFox/DiscordBotFramework/commit/6e206d1414c2886d7049e62c34549792a6d4dd54))

## [2.10.1](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.10.0...v2.10.1) (2026-09-22)


### Bug Fixes

* **interactions:** don't reply to or error-log expired interactions ([a666a1f](https://github.com/WentTheFox/DiscordBotFramework/commit/a666a1f7b12bfb41545b915d5c9920b5a6317d27))
* **logger:** keep batched webhook embeds under Discord's 6000-character total ([d25d199](https://github.com/WentTheFox/DiscordBotFramework/commit/d25d19960e8de7463515da2caa7102bbcda3be67))

# [2.10.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.9.1...v2.10.0) (2026-09-18)


### Features

* **webhook:** mute logging for Discord's own signature-conformance check ([87d029e](https://github.com/WentTheFox/DiscordBotFramework/commit/87d029e31189775be76822849bbd3397d25235b6))

## [2.9.1](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.9.0...v2.9.1) (2026-09-18)


### Bug Fixes

* **dev:** widen the coalesced-writes test's debounce margin ([2bdc882](https://github.com/WentTheFox/DiscordBotFramework/commit/2bdc882292efc8cea7178aa2344cb892333387e0))

# [2.9.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.8.0...v2.9.0) (2026-09-18)


### Features

* **api-client:** add timeoutMs support ([c800f80](https://github.com/WentTheFox/DiscordBotFramework/commit/c800f80f37e90eb2719c9dc8016b825828405b62))

# [2.8.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.7.0...v2.8.0) (2026-09-17)


### Features

* **webhook:** add opt-in verbose signature-rejection diagnostics ([e7c3f34](https://github.com/WentTheFox/DiscordBotFramework/commit/e7c3f34995ea831b786ea0cbddd76382abd8ace5))

# [2.7.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.6.0...v2.7.0) (2026-09-17)


### Features

* **webhook:** log diagnostics on signature-rejection ([7176e5c](https://github.com/WentTheFox/DiscordBotFramework/commit/7176e5cca6b716ea08409fd8c8808f3dff93c807))

# [2.6.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.5.0...v2.6.0) (2026-09-17)


### Features

* **webhook:** bridge into real discord.js Interaction instances ([2920492](https://github.com/WentTheFox/DiscordBotFramework/commit/2920492ab3cdbe70366da632c86d090f4b6eaaa0))

# [2.5.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.4.0...v2.5.0) (2026-09-17)


### Features

* **webhook:** add experimental HTTP Interactions endpoint support ([db33599](https://github.com/WentTheFox/DiscordBotFramework/commit/db335999d51d968c1af520821ac40590e9605d39))

# [2.4.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.3.0...v2.4.0) (2026-09-11)


### Features

* **client:** add gracefulRespawnSignal option to createShardManager ([9a04d52](https://github.com/WentTheFox/DiscordBotFramework/commit/9a04d52b00957201b43d17eda57bd56d7a635bd7))

# [2.3.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.2.0...v2.3.0) (2026-07-25)


### Features

* **interactions:** add RegistryName<R> to derive a registry's name union ([cc66fad](https://github.com/WentTheFox/DiscordBotFramework/commit/cc66fadbb8299d02a877237afbf7a66b0f704739))

# [2.2.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.1.0...v2.2.0) (2026-07-25)


### Features

* **commands:** accept a { $schema, commands } object root for editor autocomplete ([2363e5a](https://github.com/WentTheFox/DiscordBotFramework/commit/2363e5a4a0afed942b7c8ebc4e915c35d95641e2))

# [2.1.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v2.0.0...v2.1.0) (2026-07-24)


### Features

* **commands:** accept UPPER_SNAKE_CASE string aliases for type enums ([c0ce462](https://github.com/WentTheFox/DiscordBotFramework/commit/c0ce4628ebd8bbe0d33e532d40ecf2d7433e2569))

# [2.0.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v1.2.0...v2.0.0) (2026-07-24)


* feat(commands)!: replace getDefinition() with a validated commands.json file ([060a812](https://github.com/WentTheFox/DiscordBotFramework/commit/060a812663efc98456ca98cb2bb27c71ccdfed0f))


### BREAKING CHANGES

* BotChatInputCommand/BotContextMenuCommand no longer accept
getDefinition. buildApplicationCommandsBody's signature changes to
(commandsFile, registries, options) and now requires every command to have
a corresponding commands.json entry. Bots must author a commands.json file
(with their own composed JSON Schema for validation) and pass it to
buildApplicationCommandsBody instead of defining commands inline via
getDefinition(). fixedReplyCommandFactory drops its name/description
parameters.

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>

# [1.2.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v1.1.0...v1.2.0) (2026-07-24)


### Features

* **dev:** add createSourceReloader for whole-subtree hot reload ([0617402](https://github.com/WentTheFox/DiscordBotFramework/commit/0617402aedb6e580ea195e42f3524183d24fe408))

# [1.1.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v1.0.0...v1.1.0) (2026-07-23)


### Features

* **dev:** add createHandlerWatcher for command/interaction handler hot-reload ([fec8da9](https://github.com/WentTheFox/DiscordBotFramework/commit/fec8da9e3c8239efe91e0dbc5aea48a5178d8cdf))

# [1.0.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.3.0...v1.0.0) (2026-07-13)


* feat!: migrate logger to pino with a homegrown Discord-webhook transport ([e4a8a70](https://github.com/WentTheFox/DiscordBotFramework/commit/e4a8a702092037f9c7d843e85e5e70fdebd8e50d)), closes [Interaction#1](https://github.com/Interaction/issues/1)


### BREAKING CHANGES

* console log output now includes a colorized timestamp and
level prefix in addition to the existing bracket prefix, and the package
gains three new hard runtime dependencies (pino, pino-pretty,
pino-abstract-transport).

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>

# [0.3.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.2.6...v0.3.0) (2026-07-13)


### Features

* **api-client:** add retry with exponential backoff ([adf4cc7](https://github.com/WentTheFox/DiscordBotFramework/commit/adf4cc779415f556544cfa3911014d30a338f868))

## [0.2.6](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.2.5...v0.2.6) (2026-07-12)


### Bug Fixes

* infer modal handler's definitionArg type in flattenCommandModals ([084e3d0](https://github.com/WentTheFox/DiscordBotFramework/commit/084e3d02f55f833a592f1a9b30378b5791d993a2))

## [0.2.5](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.2.4...v0.2.5) (2026-07-12)


### Bug Fixes

* handle post-migration usernames in getUserIdentifier ([c86adcb](https://github.com/WentTheFox/DiscordBotFramework/commit/c86adcb4cf4a31a031efbd30fb7b25e24b317c9d))

## [0.2.4](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.2.3...v0.2.4) (2026-07-09)


### Bug Fixes

* infer command definitionArg type through dispatch/router options ([b6042a1](https://github.com/WentTheFox/DiscordBotFramework/commit/b6042a13f19cd28217185acdc6b3b1fe0f0154d8))

## [0.2.3](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.2.2...v0.2.3) (2026-07-09)


### Bug Fixes

* correctly infer command definitionArg type through registries ([a0efb00](https://github.com/WentTheFox/DiscordBotFramework/commit/a0efb009625d79a5901dfcb319464ecdc239b49a))

## [0.2.2](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.2.1...v0.2.2) (2026-07-09)


### Bug Fixes

* infer definitionArg type in chat-input/context-menu registries ([3d5449b](https://github.com/WentTheFox/DiscordBotFramework/commit/3d5449bda7375010afe5501bf508b3cb8012a6ed))

## [0.2.1](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.2.0...v0.2.1) (2026-07-09)


### Bug Fixes

* support enum-keyed registries in buildApplicationCommandsBody ([ec2f9af](https://github.com/WentTheFox/DiscordBotFramework/commit/ec2f9af4e9bd0ff05478623925b19da8d8267e61))

# [0.2.0](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.1.2...v0.2.0) (2026-07-08)


### Features

* add strongly-typed command/interaction registries ([3954525](https://github.com/WentTheFox/DiscordBotFramework/commit/3954525a68906a94105605aa8e13c21095295be4))

## [0.1.2](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.1.1...v0.1.2) (2026-07-08)


### Bug Fixes

* remove npm self-upgrade step from release workflow ([5eebc9e](https://github.com/WentTheFox/DiscordBotFramework/commit/5eebc9ee5d4c3cc6a15104ef8a511448f17c1aa8))

## [0.1.1](https://github.com/WentTheFox/DiscordBotFramework/compare/v0.1.0...v0.1.1) (2026-07-08)


### Bug Fixes

* rename commitlint config to .mjs for commitlint-github-action ([a1e77aa](https://github.com/WentTheFox/DiscordBotFramework/commit/a1e77aa2b996298a3587fbf40edfd2b168093717))
