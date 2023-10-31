This is a English translation of the [authlib-injector's Wiki](https://github.com/yushijinhun/authlib-injector/wiki). (WIP)

## Introduction

This project aims to:
 * Provide tools for modding Minecraft for using its customized Yggdrasil services.
 * Provide technical specifications for customizing Yggdrasil server-side, and launchers that uses those customized services. 
 * Provide players a consistent experience of non-Mojang, out of game authentication:
   * Empower players to use any launchers that implemented this specification to login to any Yggdrasil services that implemented this specification.

This project will illustrate all APIs in detail, and it will also define some non-standard Yggdrasil APIs, which is meant for the minimal Yggdrasil setup process: Only the URL of the Yggdrasil service provider is required to use the service.

If you're a developer of Yggdrasil server or launcher, or you're interested in this project, please consider watch this project to keep up with the latest development of the specification (Translator's Note: please watch the [original repository](https://github.com/yushijinhun/authlib-injector) instead of this translation).

> Developer QQ Group: 926979364, Telegram Group: [@authlib_injector](https://t.me/authlib_injector). We welcome launcher and skin site developers to join those groups. It is not encouraged for normal users to join, as the chat can be confusing for non-professionals.   

## Related Projects 
 * [yggdrasil-mock](https://github.com/yushijinhun/yggdrasil-mock)
   * A reference implementation of the Yggdrasil Server-Side Specification, and testcases for Yggdrasil API.
   * Demo site based on this project: [auth-demo.yushi.moe](https://github.com/yushijinhun/yggdrasil-mock/wiki/演示站点).
 * [BMCLAPI](https://bmclapidoc.bangbang93.com/#api-Mirrors-Mirrors_authlib_injector)
   * BMCLAPI provides a download mirror for authlib-injector.
 * [Yggdrasil API for Blessing Skin](https://blessing.netlify.app/yggdrasil-api/)
   * Yggdrasil plugin for Blessing Skin the minecraft skin index.
 * [HMCL](https://github.com/huanghongxun/HMCL)
   * HMCL v3.x supports authlib-injector.
 * [BakaXL](https://www.bakaxl.com/)
   * BakaXL 3.0 supports authlib-injector.
 * [LaunchHelper](https://github.com/Codex-in-somnio/LaunchHelper)
   * For using authlib-injector on Multicraft server manage panel, try this project.

## Recommended Public Authentication Services
 * [LittleSkin](https://littlesk.in/)
 * [Ely.by](https://ely.by/)

## Donating

If you want to support the future development of authlib-injector, please consider [Donating BMCLAPI](https://bmclapidoc.bangbang93.com/), which provides a download mirror for authlib-injector.
