# Ridgelink Releases

This repository holds public Ridgelink APKs, desktop preview packages, and release notes only. It does not contain application source.

Corresponding source, licensed under GPL-3.0-or-later, is published in the public build repository:

- Source: [notoryxappdev/Notoryx-Ridgelink](https://github.com/notoryxappdev/Notoryx-Ridgelink)
- Releases: [github.com/notoryxappdev/Notoryx-Ridgelink-Releases/releases](https://github.com/notoryxappdev/Notoryx-Ridgelink-Releases/releases)
- Current preview: [v0.5.4](https://github.com/notoryxappdev/Notoryx-Ridgelink-Releases/releases/tag/v0.5.4)

Ridgelink is an original client that can connect to [Meshtastic®](https://meshtastic.org) radios and MeshCore companion radios. The product name is Ridgelink.

Meshtastic® is a registered trademark of Meshtastic LLC. Meshtastic software components are released under various licenses, see GitHub for details. No warranty is provided - use at your own risk.

This project is not affiliated with or endorsed by the Meshtastic project.

Android preview APKs are signed with the public preview key for `app.ridgelink.debug` until a release keystore is set up. Desktop preview packages are unsigned unless certificate secrets are set. The static web client is in the source repository and is not published as a hosted site.

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

Ridgelink is software that controls a radio. It doesn't certify a transmitter, grant a license or decide whether a setting is legal. You are responsible for what your radio transmits. Before you transmit, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you. A region, a preset or a channel name in the app, or a frequency such as 915 MHz, is not proof of compliance.

- **United States, license-free use (FCC Part 15):** check the equipment authorization for your device and follow its conditions on antenna, power, installation and RF exposure. Being inside 902–928 MHz doesn't make every radio, antenna, power level, bandwidth or operating mode legal. Part 15 devices must not cause harmful interference and must accept any they receive. If the FCC tells you to stop because of harmful interference, stop until it is fixed.
- **Amateur radio (FCC Part 97):** if you operate under amateur rules instead, you need the right license and must follow the rules on bands, station identification and permitted traffic. Messages encoded to obscure their meaning are restricted, so don't assume that mesh encryption is allowed on amateur bands.
- **Outside the United States:** follow your own regulator. Frequencies, power, antenna limits, permitted modes and duty-cycle limits differ, so don't copy settings from another country without checking.
- **Bridging:** linking two meshes makes your radios repeat other people's messages on another network. Only bridge channels you have permission to bridge, and watch your airtime.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247) and [§ 97.113 (prohibited amateur transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Off-grid doesn't mean anonymous.** Public channels, node names, adverts and shared positions can be seen by anyone in range, and online too if a node that hears them passes them on. Before you share an export, log or screenshot, take out private messages, node IDs, addresses, locations and keys.
- **Your data.** Chats and nodes are stored on your device. Online maps contact outside services, which see your IP address. A bridged message leaves the protection of the network it came from.
- **Preview software.** Expect bugs, and test with your own radios before you rely on it.
- **Not for emergencies or life safety.** Delivery and range are never guaranteed. Carry another way to call for help, such as a phone, a satellite messenger or a locator beacon.
<!-- disclaimer:end -->
