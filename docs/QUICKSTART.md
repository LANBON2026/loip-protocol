# Connecting a panel

## Home Assistant via LANBON integration

No MQTT broker is required. Use Home Assistant 2026.3.0 or later. HACS is required on older compatible HA versions; HA 2026.11 and later includes Marketplace. Back up HA first.

1. Open [the LANBON installation link](https://my.home-assistant.io/redirect/hacs_repository/?owner=LANBON2026&repository=homeassistant-lanbon&category=integration). If it is not listed, add `https://github.com/LANBON2026/homeassistant-lanbon` as an Integration custom repository in HACS/Marketplace, install LANBON 0.4.0, then restart HA. The [public catalog submission](https://github.com/hacs/default/pull/15422) is pending as checked on 2026-12-02; this is not HA Core inclusion or certification.
2. On the panel enable Open Integration. Read the IP, advertised port (default 8765) and Show Token. In a Mesh installation use the current root/gateway panel's address and token, not a child's token.
3. In HA open Settings → Devices & services → Add integration → LANBON. Enter the host, port and token. Use the same trusted LAN. Never post tokens in screenshots or support messages.
4. Open the LANBON device in HA. Compare the entities with panel mode. Control one entity from HA and observe the load; operate it on the panel and confirm HA updates. Test dimmer brightness, fan speeds/light, cover open/stop/close or heater on/off as applicable.
5. Disconnect only a test panel, reconnect and check existing entities recover. For invalid authentication re-read the token; for timeouts check IP/port, root changes, LAN isolation and Open Integration. Rotate/revoke tokens from the panel to invalidate access.

For plugin updates back up HA, update LANBON and restart, retaining the integration entry and entity IDs. For rollback redownload the previous LOIP-compatible release (0.3.5) and restart, restoring a backup if required. To uninstall, remove the LANBON integration and then its HACS/Marketplace package; review dependent automations. These plugin operations do not upgrade device firmware.

## Home Assistant via MQTT

The broker is independent software and can run on the same host as HA. A separate purchased server is not required. Existing MQTT users may keep their current setup.

1. Prepare [Mosquitto](https://mosquitto.org/download/) or the [HA broker installation](https://www.home-assistant.io/integrations/mqtt/#setting-up-a-broker). Create broker credentials and connect HA's MQTT integration to that broker.
2. On the root panel enable Open Integration and Open MQTT, enter the same broker host/port, username and password, and select TLS to match the broker listener. `localhost` on the panel is the panel itself: use the broker's reachable LAN address. Do not enable TLS for a plaintext 1883 listener. Allow the panel's `loip/GATEWAY_ID/#` and its own Discovery config topics in the broker ACL.
3. Enable Discovery for automatic entities listed in [the product profile](PRODUCT-PROFILE.md). Open HA Settings → Devices & services → MQTT → Devices. Read the panel's gateway/device/component IDs from the LOIP snapshot or subscribed topics. Wait for retained state and availability.
4. For manual components, use `examples/home-assistant/light.yaml`, `fan.yaml`, `cover.yaml` or `scene.yaml`. Replace every `GATEWAY_ID`/`DEVICE_ID` and component ID with actual snapshot IDs. Merge YAML keys into the existing HA configuration (do not duplicate `mqtt:`, `automation:` or `script:`). Check configuration, then restart HA. `position.yaml` is an optional addition only for L8 covers that report position capability; merge it into that cover entry. The cover example includes its required command-forwarding automation.
5. Find manual entities under MQTT/entities; the scene example appears as a script. Control from HA, verify actual panel action and returned state, then operate locally and check HA. Check `.../result` for command errors. Messages are QoS 1; control commands must never be retained. A delivery acknowledgement alone does not prove a load changed.
6. Check offline availability by disconnecting a test panel and reconnecting it. State is retained and existing IDs should recover. If no device appears, check Discovery, HA's MQTT connection, matching broker address, credentials, TLS, ACL and the model's automatic/manual mapping. Do not expose the local API or broker publicly.

## Switching between paths

Avoid connecting the same panel through both paths to one HA: duplicate entities may result. Record existing entity IDs and automation references and back up HA. When leaving MQTT, turn off Discovery while connected so the panel clears retained configs, remove manual YAML and related forwarding automations, and review old entities. When leaving direct integration, remove the old LANBON entry. Add the new path, then deliberately update dashboards/automations and test them. No automatic entity or automation migration is promised.
