![gooofie — C#, C++, networking, firmware, cheat coding, reverse engineering](./banner.png)

## Hey, I’m gooofie 👋

You might know me from **[GoofyNest Hardware Spoofing](https://goofynest.site/)**, my GitBook on hardware privacy and spoofing at the firmware and hardware level.

**When software recognizes your PC, what exactly is it recognizing?** We follow it back through Windows, drivers, and firmware to see what each component reports and what that means for privacy.

**[Join the GoofyNest Discord](https://discord.gg/JtU8FxQnN5)** to talk hardware privacy, firmware, and reverse engineering.

I spend my free time reverse engineering software, building firmware, and figuring out how devices talk to each other. I mostly write **C#** and **C++**, with a soft spot for networking, game server tools, and cheat coding.

## I love playing Rust, but Facepunch doesn’t love me back. 💔

### My stance on hardware bans & redemption

I’m strongly against permanent hardware bans. If I get banned from a game today and sell you my PC a year from now, **why should you inherit my ban?**

I don’t believe game publishers should be able to permanently blacklist hardware that can change hands. You should be able to buy a used motherboard, SSD, or gaming PC without having to wonder what the previous owner did in a video game.

The buyer deserves a way to clear a ban they never earned. I also think the person who earned it deserves a way back.

Making mistakes, even repeatedly, doesn’t make someone a terrible human being. People grow, mature, and change. Someone who cheated at 15 shouldn’t automatically be locked out at 25. A decade of personal growth deserves more consideration than an entry in a database.

**Everyone should have a path to redemption, regardless of how many times they’ve been banned.** Longer suspensions, probation periods, and stricter conditions for repeat offenders are perfectly reasonable. I’d like players to know what they need to do to earn another chance.

I see a parallel with torrenting. If I could watch every movie and TV show legally through one convenient, affordable service, I’d have a lot less reason to go looking for torrents. I think the same idea applies to ban evasion. When every legitimate way back is closed, people start looking for workarounds.

I understand why anti-cheat systems exist. Players deserve a fair game. I also think giving someone a legitimate way back gives them something worth protecting and a reason to follow the rules.

**Accountability and forgiveness can coexist.**

### How do I know if I’m eligible for a second chance?

I’m glad Facepunch offers a [second chance in Rust](https://support.facepunchstudios.com/hc/en-us/articles/28339393042973-Ban-Second-Chances). Under its policy, players banned more than eight months ago who haven’t reoffended or evaded the ban may qualify to buy Rust again on a new account. The original ban stays in place. Repeat cheaters and hardware-banned players are excluded.

Facepunch gives players a clear warning.

> “If you're hardware banned, you’re not eligible - don’t waste your time or money.”

**How am I supposed to follow that advice if I can’t tell whether it applies to me?**

The policy tells me who qualifies. It doesn’t tell me how to check whether my own hardware is banned before I spend money. I couldn’t find an official eligibility check or an explanation of how players are notified of a hardware ban.

I shouldn’t have to buy another copy of Rust and try to join a server just to find out whether I’m allowed back. Give players a way to check first. A simple **eligible**, **ineligible**, or **eligible after this date** would answer the question without revealing how the anti-cheat works.

### What exactly does a hardware ban cover?

[Facepunch says it only issues hardware bans to repeat offenders](https://support.facepunchstudios.com/hc/en-us/articles/28339393042973-Ban-Second-Chances). That tells me **who** gets banned. It still leaves me wondering **what** gets banned.

Say I buy a used motherboard from someone I’ve never met. I put it in a PC I’ve played Rust on for years. Same account, same drives, same everything else. Could that one part be enough for the game to associate me with the previous owner’s ban?

I don’t know whether a single component can trigger that association. The policy doesn’t say. But if it can, **how is it fair to hold me responsible for what a stranger did before I owned it?**

I’m not asking for a list of the identifiers the anti-cheat checks. I want to know what protections exist for secondhand buyers, who can review a mistake, and what I’d need to show to get back into the game.

### Privacy & anti-cheat

I often find myself asking a simple question. **What’s worse, violating someone’s fundamental right to privacy or evading a ban in a video game?**

**The hardware inside my computer belongs to me.** I bought it with my own money. If a company uses information from those components to recognize me across accounts, associate me with past activity, and make decisions about me, I deserve a say in how it handles that information.

Hardware serial numbers, MAC addresses, and device fingerprints can qualify as personal data under the [GDPR, Article 4 and Recital 30](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/) when they relate to an identified or identifiable person. A chip can supply information about me just as surely as I can type it into a form.

I want governments and data protection authorities to take a closer look at anti-cheat software and hold companies accountable when they overstep. Players deserve to know what information a company collects, why it needs it, who has access, and how long it keeps it.

**Playing a video game should never come at the expense of your fundamental right to privacy.**

### Facepunch as an example

Facepunch describes the software it may run on your system in [Section 2.3 of its Terms of Service](https://facepunch.com/legal/tos).

> “anti-cheat and/or other software tools that run in the background of your device or related devices/peripherals”

Facepunch’s [Privacy Policy](https://facepunch.com/legal/privacy) says it generally keeps personal data for as long as it needs it for the original purpose. It also explains why it may keep data longer.

> “we may need to keep it to resolve a dispute, or to prevent cheating or other inappropriate activities.”

The policy gives specific time frames for some data, including up to 90 days for chat logs and seven days for Rust+ push notification history. It also says the anti-cheat provider collects data directly from players. I couldn’t find a comparable retention period for anti-cheat records in that policy.

Here’s what I’d like Facepunch and its anti-cheat provider to clarify.

- Which hardware identifiers, if any, does each company collect?
- Are those identifiers stored in their original form, hashed, or handled some other way?
- How long does each company keep those records? Does a permanent ban mean any of them are kept indefinitely?
- What happens to the association between a device and an account when the hardware changes hands?
- How can a secondhand buyer challenge a link to a previous owner?

Facepunch’s terms already direct players to support for ban questions and to Easy Anti-Cheat for appeals of bans it issues. I’d like to know what evidence a secondhand buyer can provide and how that review works.

I understand why some detection methods need to stay private. Companies can still explain what data they keep, when they delete it, and how players can correct a mistake.

**If you can remember my hardware, you should be able to tell me what you remember about it.**

## A few things I’ve built

I share most of my private projects with contributors and [supporters](#support-my-work). Donations help me buy more hardware so I can test my tools and firmware on a wider range of devices.

### Firmware & hardware

- **SabrentMP** — I built a configuration editor, firmware builder, and offline simulator for RTL9210B-based Sabrent SSD enclosures. It runs on Windows and Linux.
- **GoofyNest MAKCU** — Custom firmware for a pair of ESP32-S3 controllers that work together to connect a mouse and keyboard to a PC through a USB hub.
- **[RTL9210B-SMARTCTL](https://github.com/GoofyNest/RTL9210B-SMARTCTL)** — My research into what happens when a PC asks a USB enclosure for the identity and health of the SSD inside.

### Windows & desktop tools

- **GoofyNest Disk Prep** — A Windows utility for preparing USB drives. I added a practice mode that leaves real disks alone and an optional full readback to verify a completed write.
- **HardwareReport** — A Windows app that collects hardware information and saves reports.
- **EDID Serial Editor** — A PowerShell tool for editing monitor data, checking each block’s checksum, and verifying the saved copy byte for byte.
- **ImGui Style Lab** — A DirectX 12 playground where I experiment with layouts, colors, and controls for Dear ImGui apps.

### Games, networking & automation

- **[NetGuard](https://github.com/GoofyNest/NetGuard)** — A packet filter for Silkroad Online. I can edit a C# filter, hit save, and change the rules while players stay connected.
- **Rust tools** — I’ve built trackers for Rust clips on Twitch and Medal, plus [RustServerUpdateDumper](https://github.com/GoofyNest/RustServerUpdateDumper) to automate downloads of live and staging server updates.
- **GoofyNest Discord bot** — Handles community invites and role assignments.
- **Open World Sandbox** — My own open-world game project in Unreal Engine 5. It’s still in pre-production, and I’m building it with C++ and Blueprints.

## Support my work

If one of my tools or write-ups helped you out, you can [☕ buy me a coffee](https://buymeacoffee.com/goofynest) or donate directly.

**Litecoin (LTC)**

```text
LgAaJjCuSxjdjWDrveYnwgURNKZzFLXhJ8
```

**Bitcoin (BTC)**

```text
bc1qtr9whu2hrd07lvn4kpzma67gmupec48t53w2hq
```
