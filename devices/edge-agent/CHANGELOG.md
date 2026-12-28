# @g3/edge-agent

## 1.0.0

### Major Changes

- b9bd6f8: Door sounds have left Gearbox: Network no longer has Door Sounds or Suggest a sound, and boxes stop running the door sounds service. G3 runs them from its own external app now.

### Minor Changes

- a25cb82: Edge: choose which of your boxes run each service (network, printing, part lookup, the shop drive, door sounds), with its options, on Edge's new Services page. A box that seems to lack what a service needs is marked. The main box is gone: your team's main box keeps every service.
- 475514f: Edge boxes can show a screen on each display: on a box's page, Displays chooses what each one shows (the box's status, any web address, or a screen a team's own app's box service offers), its rotation and its touchscreen. Each display says how it's going (showing, setting up, waiting or a problem, with what went wrong). On a box with a desktop, screens open as full-screen windows while someone is signed in.
- a25cb82: Edge: add as many boxes as you like from the new Boxes page. One command on a blank box installs the agent and pairs it, an Update button keeps each box on the latest agent, and you choose which box is the main box that runs Edge's features.
- a25cb82: Edge: each box runs its features (network, printing, part lookup, the drive, door sounds) as separate services that update on their own and go back to the last version if a new one keeps failing. The Boxes page shows each box's services and hardware.
- 341f03d: Edge boxes run your team's external apps' services, each apart from the rest of the box, as a user of its own with only the permissions an admin approved. Update a box to get it.
- a25cb82: A new app, Network: the shop network's data use by device and site, blocking, the shop drive and door sounds, with the boxes that run them chosen on its Admin page. Your team's history comes over from Edge by itself. Edge is now only for adding and updating boxes.
- a62c434: Your team's apps are now all on your team's address, with the app's name after it: `1648.frcgearbox.com/orders` instead of `1648-orders.frcgearbox.com` (your team's home stays `1648.frcgearbox.com`). Old addresses show a page with the new one and a Continue button, which also brings along a kiosk's setup and any unsent scouting reports; update your bookmarks, and install Pit or Shop again from the new address. Admins: open each kiosk's old address once and press Continue, save Shop's Onshape settings once so its webhook moves, and update your edge boxes.
- 2938ca6: The match log downloader keeps the robot's network from taking the box's internet by itself, so the box's robot connection no longer needs setting up by hand.
- af84384: Edge boxes can run Pit's match log downloader: on the robot's network, a box copies the robot's match logs and uploads them to Pit, keeping each on the box for 14 days after (a setting).
- a54661c: A box chosen for printing installs CUPS by itself, so it no longer needs installing by hand.

### Patch Changes

- 81f795c: A box's display signs in with a link that works once, as the display itself rather than the admin who chose its screen, for 30 days at a time, then signs itself in again. Changing or clearing its screen, or removing the box, always signs it out first. Signed-in sessions stop working at once for a member who's turned away, and looking up a kiosk PIN is for mentors and admins only.
- 81f795c: Signing in is safer on kiosks and box displays: neither can link a new sign-in to the account it's signed in as, a display stops working once the admin who chose its screen is no longer an admin, and a display's sign-in address is no longer shown on the box's page or readable by other programs on the box.
- 341f03d: An external app's box service can read the answers to its calls out when Gearbox compressed them.
- 341f03d: A box set up with its old address can update itself again (Update said 401).
- a25cb82: Network only records the sites each device uses once an admin switches on Record sites (on Controls); switching it off deletes them. The privacy policy and terms say so, and the Edge boxes guide lists what each service needs from a box.
- a25cb82: Printing and part lookup move to the apps that use them. Shop has a Print page and, from its Admin page, a Printers page to choose which edge boxes print and set up their printers; printing can run on several boxes. Orders' Admin page chooses which boxes look up parts. Edge's Print and Printers pages are gone.
- 81f795c: A service switched off on a box no longer shows an old problem (such as a failed download) as Stopped, and a failed download says why when Edge gives a reason.

## 0.7.0

### Minor Changes

- 1273a89: Admins and mentors can manage Door Sounds. Only admins can test, approve, reject, or delete sounds. Signed-in students can submit WAV files for review and see their own submission status. Pending audio stays outside the playable library until an admin approves it; the Edge box keeps the review queue across restarts. Install the updated agent before enabling submissions in the UI.

## 0.6.0

### Minor Changes

- 74955c0: Door Sounds now has an ordered multi-selection with touch and keyboard drag handles, clearly separated clip cards, and compact sliders beneath each clip for pause and volume. Each clip has a single Pause before this clip slider that also applies on repeats. Each opening starts at the first selection and its volume; closing cancels any delay or cuts off playback immediately. Preferences persist on the Edge box. Volume control supports uncompressed PCM and floating-point WAVs.
  
  Rename clips inline while keeping their volume, pause, and playlist position.

## 0.5.0

### Minor Changes

- 5dfc5b0: Door sounds repeat while the door is open and stop when it closes. Door Sounds plays one sound at a time: a new test or door opening replaces the one playing instead of queuing behind it, and a Stop sound button silences it.
- d699aad: The edge box now keeps its own connection open to the edge worker, so printing, part lookups, door sounds and the live Network pages reach it without a Cloudflare Tunnel. The Edge Box page's Tunnel card is now a Connection card. Deployers: deploy the edge worker and install the new agent together (an older agent can't be reached by the new worker), then remove the old tunnel as described in `infra/edge/README.md`.
- 774fae8: Door sounds play through the Orange Pi 5's headphone jack by default (no Bluetooth speaker needed), and the edge README has PowerShell steps for upgrading the agent from Windows.
- d699aad: Network → Clients shows which devices are on the shop network right now, checked live on the edge box each time the page loads, including devices that never use the internet like printers. Filter the list with "Online now". The Edge Box page shows the box's LAN, WAN and public addresses. Deployers: apply migration `0004_public_ip.sql` (`pnpm --filter @g3/worker-edge run db:migrate:remote`) before deploying the edge worker.
- 883e23d: Edge works for any team with its own box: each box signs in with its team's own key, made by an admin on the Edge Box page, and each team's network data, blocking and settings are its own. Days, billing cycles and "until midnight" exceptions use the box's own time zone, which the agent now reports. Part lookups in Orders and printing in Shop use your own team's box. Deployers: follow "Edge for every team" in docs/deploy.md before merging: apply migration `0005_teams.sql`, then store G3's current box key with `box-key:set`; afterward upgrade the agent and delete the `EDGE_AGENT_KEY` secret.

### Patch Changes

- c9827c9: Amazon links look up from a phone too: the box now always asks Amazon as a desktop browser, finds the product's name in more places, and only says "bot check" when Amazon really showed a CAPTCHA. Amazon share links (a.co) are saved as the product's page, so their items go into Share-A-Cart carts, and the Carts page marks Amazon items that can't.
- 5dfc5b0: Devices with a fixed IP (or no DHCP lease) are now matched by their MAC address, so their usage, sites and online status show on one client instead of a separate "ip:" entry that never shows as online.
