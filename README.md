# Astrysk

A mobile app for your homelab. It puts the services you host yourself in one app, so you don't need a separate one for each.

![Astrysk on iPhone: a Jellyfin series, the home screen, the Jellyfin library and a film](https://raw.githubusercontent.com/abayomi185/astrysk-docs/main/static/screens/astrysk_screens.png)

[Docs](https://astrysk-docs.vercel.app) · [Discord](https://discord.gg/FRn2prM3HW)

## Applets

Each service is an applet with its own home, search and settings screens.

- Proxmox
- Ollama
- Jellyfin, on TestFlight
- Sonarr, on TestFlight
- Radarr, on TestFlight

Want another one? Ask on [Discord](https://discord.gg/FRn2prM3HW), or read [how applets work](https://astrysk-docs.vercel.app/docs/getting-started/architecture).

## Try it

Ask on [Discord](https://discord.gg/FRn2prM3HW) to join the TestFlight beta.

To run it in the iOS Simulator, you need Xcode and Yarn:

```bash
git clone https://github.com/abayomi185/astrysk-packages
cd astrysk-packages/runner
yarn install
yarn prebuild:clean
yarn ios
```

The [build docs](https://astrysk-docs.vercel.app/docs/development) cover running it on a real device.

## Licence

[GPL-3.0](./LICENSE)
