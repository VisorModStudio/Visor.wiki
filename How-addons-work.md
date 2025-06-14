## Contents
1. [API](#api)
2. [Lifecycle](#lifecycle)
4. [Addon Development](#addon-development)  


## API

API classes related to lifecycle:
- [VisorClientState](https://github.com/Phoenix-Ra/Visor/blob/dev/visor-api/src/main/java/me/phoenixra/visor/api/VisorClientState.java)
- [VRPlayMode](https://github.com/Phoenix-Ra/Visor/blob/dev/visor-api/src/main/java/me/phoenixra/visor/api/client/VRPlayMode.java)
- [VRStateMode](https://github.com/Phoenix-Ra/Visor/blob/dev/visor-api/src/main/java/me/phoenixra/visor/api/client/VRStateMode.java)

To access, you need to use VisorAPI#clientState() method


## Basics

Addons system is an essential part of Visor architecture.

It allows to modify or extend parts of the Visor without using mixins.

It is built to support many addons at once with compatibility between each other.

#### Lifecycle

Addons can be registered via VisorAPI#addonManager() only before Visor started



