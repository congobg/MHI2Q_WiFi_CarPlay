# Issue log and resolutions (QC 3638 / 5092, NVIDIA 3346)

One entry per issue: what was seen, why, the fix, and where the details are. New fixes are added at the end of their section with the next number.

- **Status values:** **Confirmed** (car, with date) · **Host-tested** · **Open** · **Not recorded** (in use, no car result written down).
- ✅ in a heading = closed (confirmed in the car).
- **Details:**
  - `FIXES.md` (QC = `AAuto-WiFi*4.9g/FIXES.md`, 3346 = `v4.9g-WiFi/FIXES.md`);
  - `WCPD_CHANGES.md`, `BTHOOK_CHANGES.md` (wcpbt);
  - `AAWD_CHANGES.md` (aawusb);
  - `WCP_HMI_CHANGES.md` (wcp_hmi);
  - the component `CHANGES.md` files.
- Overview of the whole project: `claude/handover_2026_11_29.md` (also `E:\Claude\MD\AAuto-WiFi_handover_2026-11-29.md`).
- Every item with its status and the test steps: `claude/test_list.md` (also `E:\Claude\MD\AAuto-WiFi_test_list_2026-12-04.md`).

## A. Audio

### ✅ A-01 Diag session: CarPlay / AA sound gone for good (QC)
- **Seen:** 3638, 23.11.2026. Music plays, a diagnostic session starts (`MMI_STATE_ON_DIAG`), and the sound never comes back. Only a source change helps.
- **Why:** the audio manager is away for ~3 s (`aMAvailable:false..true`). After it, the stock `restoreCurrentAudioContext` skips MEDIA: the focus is still held, but MEDIA is STOPPED, so nobody asks for it again. Putting `MS_ENT` back by hand (audroute) gave no sound either.
- **Fix:** WCP.jar v4.3 `AudioOutageGuard`. It polls `IAudioManager` every 500 ms. 2 s after the manager is back it calls `requestAudioFocus()` if needed, then `requestAudio(MEDIA, true)`, once.
  - Off: `wcp_audio_stock`.
  - Host test: 19 checks.
- **Status:** Confirmed 23.11.2026 (3638, v4.9f): sound back ~5 s after the manager. QC FIXES #33.
- **Note (27.11.2026):** the WCP.jar in the 5092 4.9f folder was the 22.11 build without `AudioOutageGuard`; the 5092 4.9g WCP.jar has it.

### ✅ A-02 Diag session after an Android Auto session: CarPlay sound to the phone, then a disconnect (3346)
- **Seen:** 3346, 23.11.2026. Only when AA ran before CarPlay: on diag the sound stops, comes back, stops for good, and the MMI source is stuck in voice control.
- **Why:** this looks like a stock bug.
  - The 3346 AudioContext keeps every connection; only `releaseConnection()` removes one.
  - AA's 158 / 160 / 161 stay in the map as RELEASED or STOPPED.
  - The restore asks for them again, and 158 (speech) starts.
- **Fix:** WCP.jar `AudioOutageGuard` (3346 version):
  - it takes out the current device's RELEASED entries and the other device's entries;
  - it releases, once, a connection of the other device that the audio manager started by itself;
  - restore as on QC (`setActiveAudioApp(terminal, 43)`, `requestAudio(1, true)`).
  - Host test: 37 checks.
- **Status:** Confirmed 23.11.2026 21:26: AA first, then CarPlay, 3 diags OK. 3346 FIXES #35.

## B. Wireless CarPlay / Android Auto (wcpd, libbthook, aawd, start-ap, WCP.jar)

### B-01 CarPlay cannot be opened again after the parking camera (blinks, back to the main menu) — reopened 28.11.2026
- **Seen:** 3638, 14.11.2026, wireless. Reverse with CarPlay on screen, VPS popup. After VPS off, `requestUI` failed 12 times until a reconnect.
- **Why (stock HMI, 3638 / 5092 / 3346):**
  - The screen is borrowed twice: once by the camera (`requestConstraintsChange`), once by the popup (`CarplayUtils` turns the HMI's request into a BORROW while the camera is active).
  - It is unborrowed only once, so the iPhone answers "screen accessory" to every request.
  - It is a timing race: the two borrows were 7 ms apart.
- **Fix:** WCP.jar v2.6l `CarPlayScreenGuard`, a proxy on the HMI's CarPlay DSI object.
  - It sends the missing unborrow(s) after the HMI's UNBORROW (`screenBorrowBalance`).
  - It unborrows before `requestUI` when a borrow is open.
  - It is re-applied every 2 s.
  - Off: `wcp_borrow_stock`.
- **v2.6l was never active (found 27.11.2026):** it asked `ctx.get(Class)`, the injector's DEFAULT scope, but the HMI keeps `CarplayDSILifecycleController` as a singleton in the CARPLAY scope. Every wcp_hmi.log said `... was not bound for scope DEFAULT_SCOPE` or `could not be instantiated for DEFAULT_SCOPE`. The old host test's mock context answered any lookup, so it did not show.
- **Fix 2:** WCP.jar v4.4 (v4.9g folders, 3638 / 5092 / 3346): the HMI's own controller is read from the injector's CARPLAY scope (`TerminalModeContext.injector.scopes[CARPLAY][class].object`). The guard never creates it and waits until the HMI has made it. Another layout: one `ctx.get(CARPLAY, class)` after 60 s.
  - Host test: `CarPlayScreenGuardTest`, 17 checks, with the firmware's own injector classes, against all 3 stock jars.
- **Status (v4.4):** Confirmed 27.11.2026 (v4.9g, WCP.jar v4.4). QC FIXES #35, 3346 #37. Details: WCP_HMI_CHANGES v2.6l, v4.4.
- **Back 28.11.2026 (3638):** after the rear view camera CarPlay could not take the screen back again.
- **Why (three stock blocks, the same in 3638 / 5092 / 3346):** v4.4 fixed only the borrow balance, and it left the camera's own borrow to the camera.
  1. Menu block: 108 sets `SMARTPHONE_SCREEN_BLOCKED_CHOICE` = 3 ("CarPlay not available"), and only 107 clears it.
  2. HMI screen restriction: `HighPriorityResourceTracker` restricts SCREEN in the TMState. The HMI then forces the screen to the main unit whatever the phone answers. That is the bounce to the main menu.
  3. The camera's borrow is still open at the phone.
- **Fix 3:** WCP.jar v4.5, "no checks on the way back" (3638 4.9g + 5.0, 5092 4.9g, 3346 v4.9g; one source). The user's request: the camera may put CarPlay in the back, but the way back to CarPlay has no checks.
  - The menu block 3 is cleared every 0.5 s.
  - At the user's pick (requestUI / requestUI2, or a screen UNTAKE / UNBORROW "user action"), before the phone gets it:
    - the restriction is lifted (TMState of StateHandlerImpl and of CarPlayDSIManager, `activeApplications` bit 0);
    - every open borrow goes back to the phone, the camera's too (one anyway when the camera is on with none counted);
    - the tracker gets `processMsg(107)` 0.3 s later.
  - The stock unborrow on that 107 is not sent a second time (one borrow, one unborrow).
  - Camera only: the tracker must be found, with no eCall and clamp S on. eCall, clamp S and AA's block (4) stay stock. With the tracker not found, the v4.4 rule applies.
  - Per firmware:
    - 3638 / 5092 read the tracker's Property fields (`eCallActive`, `clampSOff`, `rvcActive`);
    - 3346 reads its locks by `isHeld` (`ecallLock`, `powerManagerLock` = clamp S, `rvcLock`);
    - 5092's 107 also sets "MU RVC active" false and sends its own `"rvc off"` unborrow. That one is passed on as stock, so the phone gets the same two unborrows as stock.
  - Markers: `wcp_rvc_checks` (v4.4 behaviour), `wcp_borrow_stock` (all stock).
  - Picking CarPlay while still in reverse brings CarPlay to the front. That was asked for.
  - Host test: `CarPlayScreenGuardTest`, each firmware against its own stock jar and on its own JDK 8 `-source 1.3 -target 1.2` build. ALL OK: 3638 44 checks, 5092 44, 3346 42. The tracker's own processMsg runs. HotSpot refuses the stock 3346 `LockManager$Lock` (J9 runs it), so the 3346 test puts a test-only copy of that class in front of the stock jar.
- **Status:** Host-tested 28.11.2026 (3638 4.9g + 5.0, 5092 4.9g, 3346 v4.9g; the new WCP.jar is in each wcp_hmi folder). Car test open. QC FIXES #36, 3346 #38. Details: WCP_HMI_CHANGES v4.5.

### ✅ B-02 Warm boot: first CarPlay session ends ~10 s in; CarPlay back only after 40-70 s
- **Seen:** 3638, 23.11.2026, warm boots only.
- **Why:**
  1. dnsmasq lost its leases (RAM) and, not being authoritative, ignores the iPhone's INIT-REBOOT. iOS asks anew 12-15 s later, and the session stalls.
  2. wcpd then offered the ending dio_manager again.
- **Fix:**
  - wcpd v4.9c: an ended dio_manager is not offered again; it is stopped and a fresh one started. Off: `WCP_END_RECYCLE=0`.
  - v4.9d: `dhcp-authoritative` + dnsmasq `-K`, and StartSession waits for the DHCPACK (max 25 s). Off: `WCP_DHCP_AUTH=0`, `WCP_DHCP_WAIT_MS=0`.
  - 3346 port: v4.9e.
- **Status:** Confirmed 27.11.2026 (QC); 3346 DHCP OK on the car before. QC FIXES #32, 3346 #33.

### B-03 A station leaving before the session's phone is known ended CarPlay
- **Seen:** 3638, 23.11.2026: the Nothing Phone's refused pre-join station left 1 s after CONNECTED, and wcpd took it for the iPhone.
- **Fix:**
  - wcpd v4.9a: while the phone's address is unknown, a leaving station is not the CarPlay phone if it is the AA phone, or if the iPhone is known and still on the Wi-Fi.
  - aawd v4.9a: a refused connection still writes `/tmp/aaw_phone_wmac` (from ARP).
- **Status:** Not recorded.

### B-04 After AA, the iPhone never joined the Wi-Fi (12 StartSessions in 3 min)
- **Seen:** 3638, 22.11.2026.
- **Why:**
  - the Android phone stayed on the Wi-Fi and was taken for the iPhone (dio_manager restarted, offer withdrawn);
  - nothing brought the iPhone itself.
- **Fix:** wcpd v4.8: the AA phone is not the iPhone, and an iPhone that does not join gets its iAP2 link restarted. 3346 too.
- **Status:** Not recorded.

### ✅ B-05 Two iPhones: the second one could not be reached / picked; default and primary phone ignored
- **Seen:** 22.11.2026 (v4.0 / v4.1 / v4.2 / v4.3).
- **Fix:**
  - wcpd v4.2: when the phone on the link does not want CarPlay, another iPhone that asks takes its place (saved choice first).
  - v4.3: rank = saved choice > default phone > primary phone.
  - v4.4: CarPlay goes with that phone and follows a switch of the default / primary phone.
  - WCP.jar v4.2: "listed" instead of "disconnect" for a phone that is only not the saved choice.
- **Status:** Confirmed 27.11.2026.

### B-06 Wireless AA: an unpicked phone hung up every ~11 s; virtual phone dropped / published every 90 s
- **Seen:** 22.11.2026 (v4.0).
- **Fix:** aawd v4.1: a phone that is not picked is listed, not started.
- **Status:** Not recorded.

### B-07 Wireless AA: the first try after picking a listed phone failed (gal gave up after 5 s)
- **Seen:** 3638, 22.11.2026: the phone was not on the car's Wi-Fi yet (6.9 s from the pick).
- **Fix:** aawd v4.7 pre-join: a listed phone joins the Wi-Fi in the background. 3346 too.
- **Status:** Not recorded.

### ✅ B-08 Hotspot note shown during wireless AA
- **Seen:** 5092, 22.11.2026: "hotspot active -> data app". WCP.jar knew only the CarPlay phones' Wi-Fi addresses.
- **Fix:** aawd v4.6 writes `/tmp/aaw_phone_wmac` on 5092 / 3638 too (3346 already did).
- **Status:** Confirmed 27.11.2026.

### B-09 Two Android phones: the second was shut out until the first left Bluetooth
- **Fix:** aawd v4.9 + libbthook v4.9: AA goes with the saved choice > default > primary phone, and the AA channel can be kept for that phone.
- **Status:** Not recorded.

### ✅ B-10 Wireless dio_manager left over after a session blocked the next wireless CarPlay
- **Seen:** 5092, 16.11.2026: "dio_manager already running", "still waiting for dio_manager" for good.
- **Fix:** wcpd v3.4: a wireless dio_manager alive ≥30 s without a receiver while a phone waits is dumped (`wcp_dio_stuck.txt`), stopped, and restarted. `WCP_DIO_STALE_S`. Root cause: P-14.
- **Status:** Confirmed 27.11.2026 (one test).

### ✅ B-11 CarPlay not offered at all while AA held the wireless projection
- **Seen:** 3.11.2026.
- **Fix:** wcpd v2.6i: CarPlay is offered in the menu without the lock, and choosing it switches over. Off: `WCP_AA_EXCLUSIVE=1`. `/tmp/wcp_wants` for aawd.
- **Status:** Confirmed 27.11.2026.

### ✅ B-12 An Android phone taken for a CarPlay candidate (the iPhone dropped out of the menu)
- **Seen:** 3.11.2026, Nothing Phone 3a.
- **Fix:**
  - wcpd v2.6h: only known iAP2 phones are candidates.
  - libbthook v2.6h: reports say whether the phone asked for iAP2; AA phones are left out.
  - libbthook v2.6i: the AA channel is reported with the phone that asked for it (it had the iPhone's address).
- **Status:** Confirmed 27.11.2026.

### ✅ B-13 Handover went to a phone that had left Bluetooth; "it has the link already" with no link up
- **Seen:** 5092, 3.11.2026.
- **Fix:**
  - wcpd v2.6g: a candidate must have asked in the last 60 s or be connected.
  - libbthook v2.6g: the car-side target for an absent phone is held at most 30 s.
- **Status:** Confirmed 27.11.2026.

### ✅ B-14 A phone that said "CarPlay off" could never come back after CarPlay was switched on again on it
- **Seen:** 5092, 3.11.2026.
- **Fix:**
  - wcpd v2.6d: an ask ≥60 s after the last "off" makes it "not known" again.
  - v2.6f: a 15 s re-check when the phone on the link has CarPlay off itself, with back-off on repeats.
- **Status:** Confirmed 27.11.2026.

### ✅ B-15 The link stayed with a phone that has CarPlay off; nobody offered
- **Seen:** 3.11.2026.
- **Fix:** wcpd v2.6c: hard no (CarPlay off on the phone) vs soft no (set to Bluetooth in the MMI). On a hard no the link goes back to a phone that can be offered.
- **Status:** Confirmed 27.11.2026.

### ✅ B-16 Wrong phone identity when the phone sends no wireless id
- **Seen:** 3.11.2026: Dr. Feelgood's "CarPlay off" was put on the iPhone's record.
- **Fix:** wcpd v2.6b: libbthook's link address wins when there is no wireless transport id.
- **Status:** Confirmed 27.11.2026.

### B-17 btstack crash (SIGSEGV at 0 in the DID profile) with two phones connecting at once
- **Seen:** 5092, 3.11.2026, core dump.
- **Why:** the stock `DID_Query` has one shared callback slot. Two links within one query → the second answer jumps to 0.
- **Fix:** libbthook v2.6e:
  - no car-side iAP2 open while another phone connected or asked in the last 5 s;
  - only to a phone whose link is up (no paging).
- **Status:** Not recorded.

### B-18 Wireless AA projection lock held by a phone retrying after the MMI switched AA off
- **Seen:** 3.11.2026: CarPlay waited 90 s.
- **Fix:** aawd v2.6i: the lock follows AA really in use.
- **Status:** Not recorded.

### ✅ B-19 `wcp_primary_only`: the other phone got CarPlay before the default phone arrived
- **Seen:** 2.11.2026.
- **Fix:** libbthook (`wcp_phones.c`, update 4): with a default phone marked only that phone may. Before the HMI is up the saved default decides.
- **Status:** Confirmed 27.11.2026.

### ✅ B-20 First wireless attempt after USB failed / long waits: IPv6 on uap0
- **Seen:** 30.10.2026: pairing over IPv6 link-local got 404; iOS waited 25-55 s for the next StartSession.
- **First fix:** remove IPv6 on uap0 (`drop_ipv6_bg`).
- **Then (9.11, wcpd v2.6k):** the watcher itself held the AP back (BSS at 74 s on 5092) and was removed. IPv6 on uap0 now always stays; the `wcp_keep_ipv6` marker is no longer needed.
- **Status:** Confirmed 27.11.2026: IPv6 on uap0 is always kept. Details: START_AP_CHANGES.

### ✅ B-21 Wireless AA: Android rejected the 64-hex WPA2 key
- **Seen:** Android 16: "ASCII string size too large: 66".
- **Fix:** start-ap.sh uses a WPA2 passphrase (8-63 characters) instead of the raw key.
- **Status:** Confirmed 27.11.2026.

### ✅ B-22 (3346) CarPlay shown in the HMI 96 s before the iPhone was on the Wi-Fi
- **Fix:**
  - wcpd 30.10: offer only once the iPhone is on the car's Wi-Fi, with a StartSession nudge;
  - v2.6j: nudge after 2 s (not 30 s), repeats 15 s apart, 3 at most.
  - Override: `WCP_WIFI_FIRST=0`, `WCP_WIFI_NUDGE_MS`.
- **Status:** Confirmed 27.11.2026.

### ✅ B-23 (3346) Wireless AA: phones taken off Bluetooth (gal saw Bluetooth UNAVAILABLE)
- **Why:** the Bluetooth app never sent its availability to gal's BluetoothConnector. After 5 s, `updateSmartphoneMode(ANDROID_AUTO, [])` dropped every phone.
- **Fix:** libaawusb v4.7c `galbt.c` (gal of K3346 only, checked first).
- **Status:** Confirmed 27.11.2026.

### ✅ B-24 (3346) AA: "please follow the instructions on your mobile phone" after Phone menu → AA
- **Why:** after fix1, libaaproxy's focus-persist hook swallowed the main screen's switch to the native display, so the phone never knew.
- **Fix:** `3346-aaproxy-fix3`. The main-screen focus goes to the phone, and the cluster focus is set again right after. It includes fix1 (setVideoFocus resolved past gal's PLT stub) and fix2 (720p cluster in wireless sessions).
- **Status:** Confirmed (car log, Nov 2026).

### ✅ B-25 (3346) Steering-wheel Tel key sent twice to CarPlay (dials with no call; incoming call answered and ended)
- **Why:** on 3346 the stock `MFLPhoneButtonsListener` also sends the key to the iPhone, besides the VC path through our telephone gate.
- **Fix:** `3346-telkey-fix`: a patched `MFLPhoneButtonsListener` asks `GatedPhoneService.dropStockPhoneKey()`. While the gate is on, the stock key is always dropped (logged).
- **Status:** Confirmed by the user (Nov 2026).

### ✅ B-26 Parking (PDC): CarPlay a black screen after the Wi-Fi went off; back only after CarPlay off / on in the MMI
- **Seen:** 3638, 27.11.2026, v4.9f, esotrace 008. Clamp S off, the stock WLAN manager switched the Wi-Fi off ("SDIS is not equipped"), and the session ended (kConnectionErr). CarPlay picked 24 s later: a black screen.
- **Why:** dio_manager exited 60 ms after the teardown without closing the control connection, so the hook never wrote DISCONNECTED. `/tmp/wcp_session` kept STARTED:
  - wcpd took the session for running (no fresh dio_manager, "CarPlay session already running - no new offer");
  - the HMI bridge kept device 200 connected, so the MMI opened a CarPlay screen with no session behind it.
  - Ends where the phone closed first were fine.
- **Fix:** v4.9g (3638 / 5092 / 3346):
  - wcpd: CONNECTED / STARTED counts only while its dio_manager lives (the hook's `pid=`, else the wireless instance in `/tmp/wcp_dio_mode`). Otherwise DISCONNECTED is written within 1 s and the v4.9c recycle starts a fresh dio_manager. Off: `WCP_DEAD_DIO=0`.
  - wcphook: `pid=` in the session file; a destructor writes DISCONNECTED when dio_manager exits mid-session.
  - Host test: `test_deaddio.c`, 28 checks.
- **Status:** Confirmed 27.11.2026 (v4.9g): ignition off, door open, the unit went dark; ignition on - the CarPlay status was cleared, no black screen. QC FIXES #34, 3346 #36. Details: WCPD_CHANGES v4.9g.

## P. Cluster projection (libcpproxy / libaaproxy, presenters vidcp / vidaa)

### ✅ P-01 Cluster display rejected (black cluster right after start)
- **Fix:** /info cluster display cloned from `displays[0]` (keys libairplay validates), with `enabledFeatures altScreen, viewAreas`. QC/3346 FIXES #1.
- **Status:** Confirmed 27.11.2026.

### ✅ P-02 dio_manager crash in the screen thread (ip 0xfffffffe)
- **Fix:** 7-argument ScreenStreamProcessData prototype. #2.
- **Status:** Confirmed 27.11.2026.

### ✅ P-03 dio_manager crash when the cluster scene URL is sent
- **Fix:** 4-argument SendCommand ABI, completion NULL, only on the scene thread. #3.
- **Status:** Confirmed 27.11.2026.

### ✅ P-04 Cluster stream garbled / not decrypted; /info error 500
- **Fix:** connection id read as a string, correct CFGetInt64 (r0:r1), `kCFLBooleanFalse` dereferenced. #4.
- **Status:** Confirmed 27.11.2026.

### ✅ P-05 QC: torn stream / stalled accept thread
- **Fix:** one non-blocking `sendmsg` per NAL. QC #5.
- **Status:** Confirmed 27.11.2026.

### ✅ P-06 3346: vidcp exited "overflow / bad record"
- **Fix:** LE32-length records. 3346 #5.
- **Status:** Confirmed 27.11.2026.

### ✅ P-07 Hooks at unchecked fixed addresses (risk)
- **Fix:** GOT slots found by name, all validated before any write, pages RW not RWX. #6.
- **Status:** Confirmed 27.11.2026.

### ✅ P-08 Stock binaries had to be patched (DT_NEEDED)
- **Fix:** LD_PRELOAD into the stock binaries with a preload guard; wrappers. #7.
- **Status:** Confirmed 27.11.2026.

### ✅ P-09 ~50 env settings never set
- **Fix:** compiled in; the presenters get an explicit environment. #8.
- **Status:** Confirmed 27.11.2026.

### ✅ P-10 Wrong SPS/PPS for the AA cluster stream (black AA cluster)
- **Fix:** the cluster's own config locks the cache and is sent before each IDR. QC #9, 3346 #9 (`CLUSTER_OWN_CFG`); confirmed on 3346.
- **Status:** Confirmed 27.11.2026.

### ✅ P-11 3346: write access lost on the VideoSink vtable page
- **Fix:** restore the segment's own protection. 3346 #10.
- **Status:** Confirmed 27.11.2026.

### ✅ P-12 Black VC 3-4 s at connect
- **Fix:** switch to layer 46 only after 3 decoded frames (`get ... frames=`), plus `NO_SPLASH=1`. Marker `rgi_projection_nowait`. QC #11, 3346 #13.
- **Status:** Confirmed 27.11.2026.

### ✅ P-13 QC: first-picture wait always hit the 10 s fallback
- **Fix:** own ctrl port per presenter (19824 / 19825), bind INADDR_ANY with retry. QC #12.
- **Status:** Confirmed 27.11.2026.

### ✅ P-14 Wireless CarPlay: dio_manager crash / hang at every session end, then no more wireless CarPlay
- **Why:** libcpproxy kept `active_session` after the session was freed, and the scene thread's SendCommand ran on freed memory.
- **Fix:** hook `AirPlayReceiverSessionPlatformFinalize` to clear it, plus a use lock. libcpproxy v3.4. QC #30, 3346 #31.
- **Status:** Confirmed 27.11.2026.

### ✅ P-15 AA: no cluster picture after a CarPlay session (vidaa errno 17, window 46 busy)
- **Fix:** QC vidbridge v3.4: presenters hand window 46 over (`release` on the ctrl port). QC #29.
- **Status:** Confirmed 27.11.2026.

### ✅ P-16 3346: AA picked with the CarPlay offer up: two presenters on layer 46
- **Fix:** vidcp v4.7a stays idle until its CarPlay session; ctrl port retried. Off: `vidcp_no_idle`. 3346 #32.
- **Status:** Confirmed 27.11.2026.

### ✅ P-17 3346: presenter crash at session end, core written during the next connect
- **Fix:** `_exit(0)` at the end of main. 3346 #12.
- **Status:** Confirmed 27.11.2026.

### ✅ P-18 3346: AA failed on a cold boot with the phone plugged in (MTP driver reset the phone)
- **Fix:** `usblauncher.lua` skips MTP for 0x18d1 (`AltScreen.sh fixusb`). 3346 #11.
- **Status:** Confirmed 27.11.2026.

### P-19 The CarPlay map on the VC froze (cluster stream: no keyframe after a lost NAL)
- **Seen:** reported by the user 04.12.2026 (CarPlay; AA not used): the CarPlay map on the VC froze during a session.
- **Why (from the code; not yet seen in a car log):**
  - vidcp reads the cluster stream one NAL at a time into the decoder. When it fell behind, the socketpair (default buffer) filled up and `annexb_sink.c` dropped the NAL (EAGAIN, logged only every 256th time) without asking for a new IDR. The iPhone sends an IDR only at the start of the cluster stream (as on MH2p, I-34), so the decoder kept broken references.
  - A short write (the socket took only part of a big NAL) closed the presenter for the rest of dio_manager's life; vidcp exits on EOF.
  - The SPS/PPS cache was only used for the debug tee.
  - Compared with the MH2p cluster stream recovery (`E:\Claude\MD\MH2p_cluster_stream_recovery.md`).
- **Fix (libcpproxy v5.1, 3638 `AAuto-WiFi-v5.1` = v5.0 + this; one new folder, keys\ and secrets\ not copied):**
  - presenter socket buffer 512 KB, or the largest the stack takes (logged: `presenter_start: ... sndbuf= rcvbuf=`);
  - a short write is finished within 40 ms; after that the NAL is torn, but the presenter stays (only a socket error closes it);
  - after a lost NAL the scene thread sends `{type: forceKeyFrame, params: {uuid: AudiAltScreenCluster}}` until an IDR reaches the presenter: 1 per 2 s, 1 per 10 s after 5 unanswered, 20 per video connection. Off: `/mnt/ota/app/cp_kf_off`;
  - by hand (bench): `touch /tmp/cpproxy_kf`, or "k" on port 19822: one request at once;
  - SPS/PPS always cached, sent again before the next IDR when one was lost;
  - `forceKeyFrame` is in `lic/qcw_strings.txt` [alt] (`ALT_FORCE_KF`), encrypted like the other scene strings.
  - Not in this step: holding slices back until the IDR, restarting a dead vidcp (QNX spawn() with an fd map), vidcp's own stall check. Then 5092 and the NVIDIA variant (3346 / A3 frame the stream as LE32 records, with the same drop rule).
- **Status:** Host-tested 04.12.2026:
  - `libcpproxy-build_preload/tests/kf_test.c`, 50 checks (ASan/UBSan; `run_host_tests.sh cpproxy`): a clean stream; drops with the fd kept; the rate limit; the IDR answers; a short write finished; a torn NAL and the resync after it; SPS/PPS again before the IDR; the cap of 20; by hand past the cap; the trigger file; `cp_kf_off`; nothing without a connection; EPIPE closes.
  - `run_host_tests.sh lic` passes with the new string (lic_test 165, fw_test).
  - QNX build (chroot, gcc 4.9.4, `-Wall -Wextra`): libcpproxy with DEBUG_LOG=1 and 0, no warnings; the hook images `wired alt` (DEBUG_LOG=1).
  - Release scan of the DEBUG_LOG=0 library: clean (36 values).
  - Car test open (`claude/test_list.md` 2.1). QC FIXES #37. Details: `libcpproxy-build_preload/CHANGES.md` v5.1.

## R. Route guidance, VC and phone features (RGI.jar, AltScreen.jar, iAP2 hook)

### ✅ R-01 iPhone dropped ~6 s after authentication with the RG ids in `dio_manager.json`
- **Fix:** json stays stock; the hook declares the component and ids in the outgoing Identify. QC #14.
- **Status:** Confirmed 27.11.2026.

### ✅ R-02 QC: first CarPlay after a cold boot dropped (0x5200 too early)
- **Fix:** the first 0x5200 waits for libcpproxy's SessionSetup count + 1 s (max 15 s); the counter stays exported. Markers `rgi_no5200`, `rgi_start_now`. QC #15.
- **Status:** Confirmed 27.11.2026.

### ✅ R-03 QC: first session dropped with the phone plugged in at cold boot (mDNS down)
- **Fix:** RGI module start deferred 10 s after ACTIVATING. Marker `rgi_java_nodefer`. 3/3 cold starts OK. QC #16.
- **Status:** Confirmed 27.11.2026.

### ✅ R-04 3346: iAP2 stalled after 6 RG messages (mm-ipod leaked receive packets)
- **Fix:** `ipod_seam.c` rewrite of `transport_recv_pkt`. 3346 #14.
- **Status:** Confirmed 27.11.2026.

### ✅ R-05 3346: route guidance never requested
- **Fix:** 0x5200 from the 1 Hz tick after authentication. 3346 #15.
- **Status:** Confirmed 27.11.2026.

### ✅ R-06 3346: cover art stayed the default picture
- **Fix:** real libz via dlopen for the PNG. 3346 #16.
- **Status:** Confirmed 27.11.2026.

### ✅ R-07 KDK box at the wrong place in the Classic layout
- **Fix:** `syncViewSize()` uses the stored view size until function 54. Confirmed 20.10.2026. #17.
- **Status:** Confirmed 27.11.2026.

### ✅ R-08 VC kept the KDK box after a connect-time stop of an Audi route
- **Fix:** BAPBridge teardown wait, then explicit RG-off. #18.
- **Status:** Confirmed 27.11.2026.

### ✅ R-09 QC: isoTX2 restart loop during routes
- **Fix:** ScreenModule leaves the update rate alone. QC #19.
- **Status:** Confirmed 27.11.2026.

### ✅ R-10 3346: navigation kept rendering the cluster map under the projection (20-38 % CPU)
- **Fix:** `KombiMapGate` / `MapKombiFPK`. Confirmed. 3346 #19.
- **Status:** Confirmed 27.11.2026.

### ✅ R-11 Scale bar / altitude / Phonebook during a phone session
- **Fix:** only the scale is hidden (altitude marker `rgi_alt_hide`); phonebook reported unsupported. #20, 3346 #29.
- **Status:** Confirmed 27.11.2026.

### ✅ R-12 Apple Maps turn card drawn twice / flashing
- **Fix:** map-only `showUI` URL while RGI is live, off edges held 3 s. #21.
- **Status:** Confirmed 27.11.2026.

### ✅ R-13 RG stayed "live" after the route ended
- **Fix:** hold released after 2.5 s of VC silence. #22.
- **Status:** Confirmed 27.11.2026.

### ✅ R-14 AA RG only for the first route of a session
- **Fix:** static route generation. #23.
- **Status:** Confirmed 27.11.2026.

### ✅ R-15 Empty-tank range sent to the iPhone
- **Fix:** total only when positive, never 0 km. #24.
- **Status:** Confirmed 27.11.2026.

### ✅ R-16 Phone tab: hold through HID FLASH ended a single call
- **Fix:** hold / mute via iAP2 status updates. #25.
- **Status:** Confirmed 27.11.2026.

### ✅ R-17 3346: maneuver_render never ran
- **Fix:** `maneuver_render_HL`, later `maneuver_render_HQ` for both. 3346 #26.
- **Status:** Confirmed 27.11.2026.

### ✅ R-18 QC: VC map and street name blinked once ~7 s into every session
- **Fix:** RGI.jar v3.4: scene and scale gate at ACTIVATING; BAP clears only after our RG was shown. QC #31 (not needed on 3346).
- **Status:** Confirmed 27.11.2026.

## X. Build, packaging, logging

### X-01 Stale objects / old binaries packed after failed builds
- **Fix:** every script cleans first and stops with BUILD FAILED. QC #13, #26.

### X-02 Java always logged; log switches scattered
- **Fix:** `/mnt/ota/app/debug_java`, `debug_hook`, `debug_video`; read live. #27.

### X-03 Build options only inside each script
- **Fix:** `build_all.bat [DEBUG_LOG=..] [NO_SPLASH=..] ...` passes them through. #28.

### X-04 3346: old cores / logs mixed with the new install
- **Fix:** `AltScreen.sh install` clears them. 3346 #34.
