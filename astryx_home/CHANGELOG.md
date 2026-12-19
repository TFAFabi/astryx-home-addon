# Changelog

## 0.5.1
- ChatGPT now knows when this add-on is out of date and asks you to update it, instead of working around problems that a newer version already fixes.

## 0.5.0
- Dashboards in one step: one approval creates a new dashboard and fills it in. Dashboards that were never edited (including the built-in one) can be designed straight away; no more "save it in Home Assistant first".
- The approval card previews the real dashboard: its background, tabs and how many cards each has.
- ChatGPT is told to finish the job itself and never to show made-up mockups.

## 0.4.9
- After installing an app, the card lists what's still to do (sign in on its web page, fill in its settings, read its documentation) with an "Open in Home Assistant" button, and ChatGPT tells you the same. Apps with a web page are also added to the sidebar.

## 0.4.8
- Approve and Cancel show a spinner ("Applying…") right away, and come back if something fails.
- Installing an app also turns on Start on boot, Watchdog and Auto update, then starts it. The card names the app ("Install Tailscale") and says what will be set up.

## 0.4.7
- "Copy code" on the pairing screen works inside Home Assistant, and says "Press Ctrl+C" if your browser still blocks it.

## 0.4.6
- The card-only approval tools no longer ask ChatGPT to draw a card of their own.

## 0.4.5
- Approve in ChatGPT, every time: any Astryx card in the chat now shows open change requests with Approve and Cancel at the top, even when ChatGPT shows only one card per reply.
- Looking something up shows a plain "Found" list, sensors included, instead of asking "Which one did you mean?".

## 0.4.4
- "Toggle" works for lights, fans, blinds, speakers and thermostats, and everyday controls never ask for approval, however ChatGPT phrases them.
- Asking about one device shows just that device's card instead of the whole home.
- Approvals point you to the card in the chat, not to Home Assistant.

## 0.4.3
- Fixed "Couldn't open home panel" in ChatGPT: cards now open in chats connected before 0.4.

## 0.4.2
- Fixed card spacing: sections no longer touch, the thermostat's − and + sit beside the temperature, and car buttons stay in one row on phones.

## 0.4.1
- New look for chat cards: tiles with big, easy-to-read numbers, coloured status badges and tappable level bars for brightness, volume, fan speed and blinds.
- Car card with a battery bar, range, inside temperature, doors and one-tap actions.
- Calmer approval card: what happens, what's worth knowing, then Cancel or Approve.

## 0.4.0
- Approve in chat: changes that need your OK show a card in ChatGPT explaining what will happen and any risk, with Approve and Cancel. Only your tap approves; the assistant cannot. You can turn this off with "Allow approvals in ChatGPT".
- Device cards in chat: lamps with brightness, warmth and colours; speakers and TVs with playback and volume; thermostats with target and modes; blinds with a live window; locks; fans; cars with battery, range, location, preconditioning, locks, trunk and charging; and any other device with its readings and actions.
- "Which one did you mean?" and "Who's asking?" cards with tap-to-choose.
- ChatGPT shows only the card each answer needs instead of the whole app.

## 0.3.0
- ChatGPT understands everyday names: "my desk lamp", "the dining blinds". For personal requests it asks who is speaking, matches that person's rooms and devices, and offers a choice when several devices fit.
- Blinds and shades open, stop and close straight from the panel and from chat.
- The ChatGPT panel refreshes live, reacts instantly to taps, shows who is home and a "Recently" feed, offers suggested questions per room and can go full screen.
- A clear warning appears when ChatGPT is connected to sample devices instead of your home.
- New tools: automation and script traces ("why didn't it run?"), activity log, template testing, blueprint import and adding app repositories.
- Integration passwords and keys are never collected in chat; ChatGPT sends you to Home Assistant to type them.

## 0.2.3
- Softer yard shading on the house map in dark mode.
- Release notes now appear in the Home Assistant update dialog.

## 0.2.2
- The app now stops cleanly when Home Assistant restarts or stops it.

## 0.2.1
- Rooms you can control get the biggest tiles on the house map.
- Room temperatures ignore a single odd sensor.

## 0.2.0
- New home screen: a live house map built from your Home Assistant areas. Rooms glow when their lights are on and show temperature, humidity, blinds, heating and music. Tap a room to control everything in it.
- Uses your real home by default. Lights, fans, climate and media respond right away; locks, configuration and system changes still wait for your approval in the Review tab.

## 0.1.1
- First release from the Astryx Home app repository, with automatic updates.
