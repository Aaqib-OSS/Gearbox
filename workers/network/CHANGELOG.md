# @g3/worker-network

## 1.0.0

### Major Changes

- b9bd6f8: Door sounds have left Gearbox: Network no longer has Door Sounds or Suggest a sound, and boxes stop running the door sounds service. G3 runs them from its own external app now.
- a62c434: Your team's apps are now all on your team's address, with the app's name after it: `1648.frcgearbox.com/orders` instead of `1648-orders.frcgearbox.com` (your team's home stays `1648.frcgearbox.com`). Old addresses show a page with the new one and a Continue button, which also brings along a kiosk's setup and any unsent scouting reports; update your bookmarks, and install Pit or Shop again from the new address. Admins: open each kiosk's old address once and press Continue, save Shop's Onshape settings once so its webhook moves, and update your edge boxes.

### Minor Changes

- a25cb82: A new app, Network: the shop network's data use by device and site, blocking, the shop drive and door sounds, with the boxes that run them chosen on its Admin page. Your team's history comes over from Edge by itself. Edge is now only for adding and updating boxes.
- a25cb82: Network only records the sites each device uses once an admin switches on Record sites (on Controls); switching it off deletes them. The privacy policy and terms say so, and the Edge boxes guide lists what each service needs from a box.

### Patch Changes

- 73080a0: The menu's "Need help?" link is now called Docs. Portal's guide to setting up an edge box from scratch is new, and Portal's external apps notice is shorter.
- 7105203: Edge and Network say they're in beta, in a shorter, yellow notice.
- 341f03d: Pages outside your team's address and Gearbox's own, such as a team's own external app, can no longer call your team's apps while you're signed in.
- Updated dependencies [73080a0]
- Updated dependencies [341f03d]
- Updated dependencies [a62c434]
- Updated dependencies [341f03d]
- Updated dependencies [a25cb82]
  - @g3/worker-orders@3.0.0
