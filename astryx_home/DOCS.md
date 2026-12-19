# Astryx Home

The app starts in **Demo home**. You can try controls and approve changes to fictional devices. Demo changes reset on restart. The local panel works without ChatGPT.

## Connecting

The installer must first configure a trusted Astryx relay. When the plugin is available in your account, choose Connect in ChatGPT. In Home Assistant open Astryx Home, choose Set up and Get pairing code. Copy the code to the trusted connection page within five minutes. Never type it into chat.

Try “Show my living room” or “Which devices need attention?”

Open Review in Astryx Home for pending changes. Only approve when you recognize the device and understand the action. If unsure, reject the request. Configuration changes have local recovery copies. Review undo is available while the copy is retained and the current version matches.

## Installer settings

- Keep simulate enabled for testing. Disabling it switches the entire add-on to the real home. Switching modes requires pairing again. The add-on itself requests administrative API access and a writable configuration mount, even when running the simulation.
- Keep review_all enabled to require local approval for every change. Turning it off lets basic lights, fans, climate and media respond immediately. ChatGPT may also ask for confirmation.

- Keep host_relay off for shared hosting. Set relay_url to the HTTPS origin from the trusted operator. Leave the optional network port disabled.
- Private hosting on this Pi requires host_relay, a dedicated HTTPS reverse proxy to port 8787, the public relay_url and an exact oauth_redirect from ChatGPT. Never expose the unencrypted port publicly.
- advanced enables configuration, system tasks and diagnostic requests. terminal enables a small set of extra container diagnostics. Both start off.
- Disconnect under connection settings to remove access and clear local request history. Also remove the connection in ChatGPT.

Use the 64-bit OS on a Raspberry Pi 4. A first installation builds locally and can take several minutes. This early release needs testing on a noncritical home. Make a separate backup before enabling administration.
