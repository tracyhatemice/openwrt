![OpenWrt logo](include/logo.png)

OpenWrt Project is a Linux operating system targeting embedded devices. Instead
of trying to create a single, static firmware, OpenWrt provides a fully
writable filesystem with package management. This frees you from the
application selection and configuration provided by the vendor and allows you
to customize the device through the use of packages to suit any application.
For developers, OpenWrt is the framework to build an application without having
to build a complete firmware around it; for users this means the ability for
full customization, to use the device in ways never envisioned.

Sunshine!

## Fork notes: patches imported over vanilla

This fork tracks OpenWrt `main` plus a small set of MediaTek WiFi and SoC/Ethernet
patches for the **GL.iNet GL-MT6000** (MT7986 + MT7976, target `mediatek/filogic`,
WiFi-6 / mt7915 driver family). Patches are imported on top of vanilla and recorded
here for provenance and traceability.

| Package | What was imported | From | Upstream origin |
|---|---|---|---|
| **kernel / target** (`mediatek/filogic`, 6.18) | 25 MTK patches (`999-*`) added under `target/linux/mediatek/patches-6.18/`, **29** fork-added files in that directory in total (`999-*` plus `402`, `947`, `948`, `954`), with **none** removed (`999-9913` dropped 2026-11-01, superseded by upstream pending `793-03`; `954` reduced to two hunks and `999-9914` rebased the same day, see the cherry-pick notes). Verify the delta — not the total — with `comm -23 <(ls target/linux/mediatek/patches-6.18/ \| sort) <(git ls-tree --name-only vanilla/main target/linux/mediatek/patches-6.18/ \| sed 's\|.*/\|\|' \| sort) \| wc -l`. The **absolute** count (163 as of 2026-09-04, against 136 in vanilla) is not a useful figure and should not be quoted here: it moves whenever upstream adds or drops a mediatek patch of its own, independently of this fork. It has already gone stale twice this way — an old "140 = 117 vanilla + …" breakdown was wrong before this branch even started, and the "156" recorded on 2026-08-30 drifted to 163 purely because upstream landed seven mediatek patches (Adtran SmartRG support and the `leds-smartrg` series) in the 2026-09-04 sync — `mtk_eth_soc` RSS/LRO, jumbo frames, 2.5G rate limit, NAPI tuning; `mtk_wed` (Wireless Ethernet Dispatch) hwrro/SER/cleanup/reset fixes; plus mt7981/mt7986 DTS (RSS irqs, PMU) and USB power control. `999-9911`/`999-9912` dropped 2026-07-24 as byte-identical subsets of the ported `954` (see PPE/WED port below). `999-2710`/`999-2711` (RSS) re-based 2026-07-25 onto the current feed (`25.12` `999-eth-08`/`999-eth-09`; pesa's copies were the 24.10-era version): `2711` gained the feed's XDP statistics lock (`19c458b51`) on 2026-11-07; `2710` payload-identical to `999-eth-08` (`lro_alt_timer` into the pdma reg map, fixed `MTK_PDMA_LRO_ALT_REFRESH_TIMER` define dropped; its sole `mtk_hwlro_rx_init` user converted in `2711`, mirroring feed `999-eth-10` which we don't carry — HW LRO is off on filogic and would contend with RSS for rx rings 1-3 on netsys_v2); `2711` carries the `999-eth-09` header and form (`desc_shift == const_ilog2()` type checks, feed caps layout) adapted for the 6.18 IRQ rework, keeping the fork hardening (rss_num/caps guards in ethtool ops, indirection-table bounds check + extack, `dev_err_probe` on missing PDMA IRQs) and pesa extras (multi-queue netdev registration + `skb_record_rx_queue`, mt7986 ring sizing tx 4K / rx 1K×4); the ethtool hfunc reporting bug fixed inline (feed's `if (rxfh->hfunc)` is a stale NULL-check from the old `u8 *hfunc` API that never fires on GET) — `999-9903` dropped as absorbed. Four more MTK patches ported 2026-08-30 from pesa1234 `next-r4.9.2.rss.mtk`; one of them, `197-…correct-timer-frequency`, is **no longer a fork delta** — PR 24943 merged upstream 2026-09-07 and vanilla now carries that file, so the fork's commit auto-dropped on the next rebase exactly as the verbatim-pick restructure intended. The other three are `999-9919`/`999-9920`/`999-9921` (`mtk_eth_soc`: optimise SRAM RX descriptor reads, switch to a per-MAC SGMII syscfg0 mask instead of a shared one, fix a spurious MDIO timeout — pesa `de30e8730a`/`f0f707ee4e`/`406ea292e3`; `9919` updated 2026-10-06 to pesa's `c44ac1df91`, which adds a `dma_rmb()` after the `RX_DMA_DONE` check on both the SRAM fast path and the `READ_ONCE()` path — the SRAM is mapped write-combining and the other rings are coherent DMA memory, so without the barrier the CPU may sample descriptor metadata before the ownership word). **2026-09-26:** upstream `2ff6d12554` ("generic: restore EEE support on mt753x and mtk_eth_soc", backport `947-v7.3-…-populate-lpi_interfaces-to-fix-EEE-support`; 6.18.53 stable folded that backport in, so since the 2026-10-06 sync the line comes from the tarball, not a patch) added `MTK_GMAC_EEE` to `MT7981_CAPS` — the caps line that `2711` (RSS), `9902` (RSS off on mt7981) and `9909` (jumbo frames on mt7981) each rewrite in turn, so `2711`'s `.h` hunk stopped applying. The new flag is threaded through all three; the composed `MT7981_CAPS` is now EEE on, RSS off, 9K RX on, which means **OpenWrt One inherits upstream's restored GMAC EEE**. `MT7986_CAPS` (`9908`) was not touched upstream and is unchanged. Payload lines are otherwise byte-identical to before; the rest of that sync's `refresh` was context/offset drift only. **2026-09-26 (pesa `next-r4.11.0.rss.zwdfs.mtk` check):** `999-9923` added verbatim (MediaTek Mason Chang via pesa `509a0aaf4e`: free `ring->data` when `mtk_create_page_pool()` fails, a leak on the error path); and `2711` now registers the 6.18 `get_rx_ring_count` ethtool callback and drops the `ETHTOOL_GRXRINGS` case from `mtk_get_rxnfc()` (ported from pesa `5847e3bcfc`, hand-applied to our differently-styled `2711`). The 6.18.52 core's `ethtool_get_rx_ring_count()` still falls back to `GRXRINGS`, so this is API hygiene rather than a fix; behaviour is unchanged (RSS rings when RSS is on, else the LRO ring count, else 0). **2026-10-24 (pesa `next-r4.12.0.rss.mtk` check):** `999-9925` added verbatim (MediaTek Mason Chang, mtk-openwrt-feeds `241d86421`, via pesa `bad8d6c6a2`): the TX DMA of every NETSYS version needs `SDL >= 16`, but upstream's small-fragment workaround (`mtk_skb_has_small_frag()` + `skb_linearize()`) only ran on NETSYS v1, so MT7981/MT7986 were still exposed to TX DMA errors on fragments shorter than 16 bytes; the `mtk_is_netsys_v1()` guard is dropped in both the GSO validity check and the xmit path. The same check also brought five upstream mt7530 backports into `generic/backport-6.18/` (`721-03..07`, see the cherry-pick notes below). **2026-12-12 (pesa `next-r4.20.0.rss.sfo-mq.mtk` check):** `999-9915` updated (`cfb38cd512`) so non-DSA GMACs split only the QDMA queues past the DSA ranges (`eth1` WAN on GL-MT6000 gets queues `8–15`), keeping WAN traffic off DSA user-port queues `3–7` that enforce LAN link-speed rate limits; added `999-9926` (MilkFlint `990-06` via `256c641d77`, adapted to our `999-2711` `soc->rx.desc_shift` condition: clear the 2-bit `MTK_RING_AUTO_LERAN_MODE` field before OR-ing `MTK_RING_PSE_MODE` in `mtk_rss_init()`, fixing MT7986 RSS rings stuck in auto-learn mode `3`); and added `999-9927` (MilkFlint `990-05` + `990-16` via `8f4de09434`: sample RX DIM counters per ring under `rx_dim_sample_lock` trylock, count an RX event only after verifying the ring IRQ belongs to the ring, and leave `mtk_handle_status_irq()` to ring 0 among RX NAPIs). **2026-12-19 (pesa `next-r5.0.0.rss.sfo-sqm.mtk` check):** `999-2711` adapted to upstream `736` RX DMA address reset; `999-9902` (disable RSS on MT7981) **dropped**, `999-9909` updated for `MTK_RSS`, and `999-9933` added (`e9c8d67325`, gating `MTK_CDMP_STAG_EN` on DT DSA conduit presence so OpenWrt One MT7981 gains multi-ring RSS while GL-MT6000 MT7531 keeps `MTK_CDMP_STAG_EN`, keeping the fork mediatek delta at **29** files); also added `generic/hack-6.18/999-718` (`01f7ae9deb`, MilkFlint `220adc625b54`: `sch_cake` split-GSO batch enqueue without per-segment repeats) | pesa1234 `next-r4.8.3.rss.mtk` (synced; `2710`/`2711` since re-aligned to the MTK feed form); 4 new 2026-08-30 patches from `next-r4.9.2.rss.mtk`; `999-9915`/`9926`/`9927` from `next-r4.20.0.rss.sfo-mq.mtk`; `999-9933`/`999-718` from `next-r5.0.0.rss.sfo-sqm.mtk` | MediaTek `mtk-openwrt-feeds` `mtk_eth_soc` / WED downstream (`999-9926`/`9927`/`999-718` are MilkFlint / OddBlueDog) |
| **mac80211** | **25** patches in `package/kernel/mac80211/patches/mtk/` (21 MTK WiFi-6 patches after `0009-…-do-not-setup-twt-when-twt-responder-is-` was dropped 2026-09-26 because backports 7.2 carries the same `twt_responder` guard at the top of `ieee80211_process_rx_twt_action()` and `0071-mtk-mac80211-Fix-channel-switch-punct-bitmap-would-b` was dropped 2026-12-12 as superseded by vanilla `subsys/590-wifi-mac80211-preserve-puncturing-bitmap-in-HT-VHT-C`, plus `9999-03-mac80211-keep-the-operation-elements-of-the-beacon-after-csa` added 2026-11-28 from pesa `c4ef3ae060` so `cfg80211_beacon_dup()` repoints `ht_oper`/`vht_oper`/`he_oper`/`eht_oper` into the copied tail across CSA and BSS color changes instead of leaving them `NULL` and transiently dropping stations to 20 MHz, `9999-05-mac80211-accept-a-repeated-ADDBA-request-when-the-driver-reorders` added 2026-12-05 from pesa `402a17ebf7` so `sta_ampdu_mlme` keeps each valid RX BA session's timeout beside `tid_rx_token` and accepts repeated ADDBA requests when `tid_rx` is `NULL` on `SUPPORTS_REORDERING_BUFFER` drivers like `mt76`, `9999-06-mac80211-estimate-voice-frames-by-their-block-ack-session` added 2026-12-12 from pesa `7e840908a3` so AQL estimates `IEEE80211_AC_VO` frames as aggregated only when the TID TXQ has an active BA session, and `9999-07-mac80211-keep-the-VHT-MCS-map-of-the-2.4-GHz-stations` added 2026-12-19 from pesa `9cd3b66ac7` so 2.4 GHz `vendor_vht` STAs retain their VHT MCS map without setting `vht_supported`; `0031`/`0032`/`9902` re-anchored 2026-12-12 onto expanded `subsys/`), plus 2 lines in `package/kernel/mac80211/Makefile` registering the `mtk/` patch subdir (applied right after `subsys/`) | pesa1234 branch `next-r4.8.3.rss.mtk` (backports **6.18.26**), copied verbatim; `9999-03`/`05` from `next-r4.14.1.rss.mtk`; `9999-06` from `next-r4.20.0.rss.sfo-mq.mtk`; `9999-07` from `next-r5.0.0.rss.sfo-sqm.mtk` | MediaTek `mtk-openwrt-feeds` WiFi-6 set (`autobuild/autobuild_5.4_mac80211_release/.../mac80211/patches/subsys/`), which pesa1234 relocates to a `mtk/` subdir (`9999-03`/`9999-07` are pesa-original; `9999-05`/`9999-06` are MilkFlint / OddBlueDog) |
| **hostapd** | **26** patches in `package/network/services/hostapd/patches/mtk/` (`mtk/0043-mtk-hostapd-carry-mbssid-ie-during-csa` dropped 2026-12-12 as superseded by vanilla `958-MBSSID-keep-the-profiles-in-the-Beacon-frames-of-a-c`), plus a `Build/Patch` block in `package/network/services/hostapd/Makefile` applying the `mtk/` subdir after the base patches. Same hostapd source as vanilla, currently **`2026-12-03`** (`96e58eab`, `PKG_RELEASE:=6`, bumped upstream after `514ed9c98e` dropped `050-Fix-OpenWrt-13156.patch`); `mtk/0013` (EDCCA), `mtk/0014` (MU), `mtk/0016` (iBF), `mtk/0017`, `mtk/0020` (AMSDU), and `mtk/0041` (STA TX queue params) re-anchored for vanilla updates (`0013`/`0016`/`0017`/`0020` re-anchored 2026-12-12 onto `2026-12-03`; 2026-12-19: `mtk/999-avoid-clearing-vht-160-support-during-downgrading-bw` adapted to `hostapd_set_vht_capab_160()` after upstream patch `157`, `7755f29e70`; 2026-08-06: `CONFIG_AFC` block; `0015`/`0020` re-anchored 2026-09-26 at `-F0`; 2026-11-01: `CONFIG_ROBUST_AV` / `scs.h`; `mtk/0026` adapted 2026-10-09 for `iface->bss_colors_in_use`); all 26 `mtk/` patches apply at zero fuzz (**2027-01-02:** `mtk/0013` moves `edcca_mode_str()` out of the `#ifdef CONFIG_WPS` helper area next to `hostapd_ctrl_iface_set_edcca()`, from pesa `next-r5.0.1.rss.sfo-sqm.mtk`). Vanilla base patches untouched apart from one fork-added patch: `999-ft-defer-PTK-installation-for-unassociated-AP-clients` (PR 26652, renamed from `928` after vanilla `988`/`999` MLD patches on `2026-12-03` — see the cherry-pick notes). Fork-local `mtk/999-004` (2026-09-26) pins `MTK_VENDOR_ATTR_WIRELESS_CTRL_CERT = 9` so hostapd's copy of the wireless-control enum matches mt76's (`CERT` 9 / `RTS_SIGTA` 10, where hostapd had let them fall to 8 / 9). Latent today, since hostapd emits neither attribute, but a future `RTS_SIGTA` set would have landed on the driver's `CERT` slot and flipped certification mode. It is the one `mtk_vendor.h` hunk of pesa's `999-002-fix-mtk-vendor-control-error-handling` (`577d51786a`); the rest of that patch (vendor-dump hardening) is not taken. Fork-local `mtk/999-005` (2026-10-24, MediaTek StanleyYP Wang `0261` from mtk-openwrt-feeds 25.12, pesa's `999-007` taken verbatim and renumbered into our sequence) initialises `iface->radar_background.channel = -1` in `hostapd_handle_dfs()`, so a hostapd restarted after a crash or a kill under an ETSI regdomain does not reuse a stale background-radar channel. His `999-008` (WPS dual-band detection at PBC activation) is not taken, WPS is unused here. BW160 EDCCA read-back was **actually broken end-to-end before this branch**, not merely incomplete: `mtk/0013`'s `edcca_info_handler()` requires `MTK_VENDOR_ATTR_EDCCA_DUMP_SEC160_VAL` in the vendor dump reply and `return NL_SKIP`s (leaving the fourth `edcca_threshold` value unpopulated) when it's absent, but the mt76 driver's dump handler never sent that attribute — only `PRI20`/`SEC40`/`SEC80`. Fixed since 2026-08-30: the mt76 vendor dump reply now also returns `SEC160_VAL` (`9999-04`, `nla_put_u8`), so `GET_EDCCA threshold` **succeeds** instead of returning nothing. **Measured on hardware 2026-09-05 (nebula, phy1 actually operating at 160 MHz), and the original wording here was too strong:** the set direction is confirmed working end to end — the driver logs `EDCCA threshold request accepted by driver: BW20=-60 BW40=-62 BW80=-59 BW160=-54` — but the read-back reports `BW20: 0xc4, BW40: 0xc2, BW80: 0xc5, BW160: 0x0`. The BW160 slot comes back **zero**, and the cause is below this fork: `mt7915_mcu_get_edcca()` copies all four bytes of `struct mt7915_mcu_edcca_info.info[4]` straight from the MCU reply, so the firmware simply does not populate slot 3 on read-back. Nothing in the `9999-04` / hostapd `999-003` chain drops it. So the accurate claim is that read-back tooling now sees the BW160 *attribute* (previously its absence made `edcca_info_handler()` `NL_SKIP` and fail the whole GET), not that it sees the configured value. **Resolved 2026-10-24:** the cause was in `9999-04` after all, see the mt76 row — the firmware has no fourth threshold; the 4-byte `setting[]` misaligned the MCU command so the compensation never reached the firmware, and the 4-byte reply read was returning `fginit` as BW160. With the rework the firmware gets its 8-byte layout back, SEC160 is accepted and ignored on SET and reported as 0 on GET by design, so `BW160: 0x0` is the expected read-back and the configured compensation is now actually applied. Note also that `GET_EDCCA` takes words — `enable` / `compensation` / `threshold` — not bandwidth indices. pesa1234's r4.9.2 hostapd delta (`599c78e55d`, touching `mtk/0013`/`0015`/`0016`/`0020`/`0041`/`0116`) was **not** taken here — this fork re-anchored those same patches for the hostapd 2.12 base independently, in `dc0fb275b0` | pesa1234 `next-r4.8.3.rss.mtk`, copied verbatim | MediaTek `mtk-openwrt-feeds` WiFi-6 hostapd set (`autobuild/autobuild_5.4_mac80211_release/.../hostapd/patches`). vs feed: 5 identical, 12 modified (mostly trailer/typo; `0013` EDCCA & `0116` txpower are real rewrites), 8 pesa-original |
| **mt76** | **109** mt7915 patches in `package/kernel/mt76/patches/` (flat), plus a Makefile delta reduced on 2026-11-01 to an `else` branch of upstream's new `CONFIG_PACKAGE_CFG80211_TESTMODE` gate (testmode stays on unconditionally for the MTK testmode patches) and the `MAC80211_DEBUGFS` pass-through (with vanilla's `NOSTDINC_FLAGS += -DCONFIG_MAC80211_DEBUGFS` since 2026-12-12); the old `Build/Compile` override is gone, upstream's `$(KERNEL_MAKE)` form is used. Source pin on **upstream `openwrt/mt76` pending `8ff5a5a13ace`** (`2026-12-17`, aligned with vanilla; previously `d51a5f8f10cf` of 2026-12-09, `10be1829783c` of 2026-11-27, `281d2406019b` of 2026-11-20, `0936617dc529` of 2026-10-28, `467ae2e3f1` of 2026-10-08 and `be5ce791` of 2026-09-01), which ships the newer mt7986 firmware **and native HW ATF/VoW** — so no custom fork is needed. Local deltas vs pesa's stack: `2004-wed-HW-ATF` **dropped** (it duplicated upstream's now-native VoW), its developer tuning knobs re-added on top of upstream as `9999-07-…-add-vow-debugfs-tuning-knobs`; `1032-…-Establish-BA-in-VO-queue` **dropped** (upstream now allows TX aggregation on the VO queue natively); `1012-…-testmode` re-anchored over upstream's `add_interface` failure-unwind (unwind logic inlined into `init_vif`); `2016-…-refine-twt` shrunk (its mac.c unlink-on-reject hunk is now upstream); `9999-08-…-fix-vow-band-after-init-vif-split` moves upstream's `mt7915_mcu_set_vow_band()` into `init_vif()` after pesa's `1012` splits it out of `add_interface()` (also covers testmode's iBF-cal second vif; adopted from pesa's r4.9.1 807e449d22). **2026-08-30 r4.9.2 import** (92 → **102**): 9 of pesa's 10 new fork-local airtime/air-monitor patches taken verbatim from `next-r4.9.2.rss.mtk` — `9999-09` (harden-air-monitor-vendor-abi), `9999-10` (serialize-air-monitor-state), `9999-11` (survey-spike-filter-time-aware), `9999-12` (keep-airtime-counters-driver-private), `9999-13` (scale-airtime-filter-with-poll-delay), `9999-14` (poll-airtime-once-per-device), `9999-15` (defer-airtime-counter-reset), `9999-16` (airtime-feature-param-read-only) and `9999-18` (fix-kernel-panic-in-tx-scheduling-on-dual-band-Wi-Fi-6). `9999-17` (fix-stranded-frames-in-tx-scheduler, pesa `bec97cd705`) is **not** imported: it's Felix Fietkau's upstream mt76 fix dated 2026-07-22, already carried by our pin `2c84469c` (2026-08-18) — applying it triggers "Reversed (or previously applied) patch detected". So the imported run is `9999-09` through `9999-16` plus `9999-18`, **not** a contiguous `09..18`. Four of the nine (`9999-10`, `9999-11`, `9999-15`, `9999-16`) needed re-anchoring, across five failing hunks with **two distinct causes** — neither is drift between the two forks' mt76 pins. (1) **Truncated trailing context**: `9999-11` hunk #3 and `9999-15`'s `mac.c` hunk carry trailing context 1-2 lines shorter than a standard unified diff, which GNU patch's `-F0` matcher refuses even when every line present, including the one it truncated after, matches the tree byte for byte. (2) **Stale quoted context text**, unrelated to length — full 3-line context, but the context itself no longer matches either tree: `9999-16` quotes the pre-expansion register-table form `[INT_SOURCE_CSR] = MT_INT_SOURCE_CSR,` where both trees have long since carried the literal `[INT_SOURCE_CSR] = 0xd7010,`; `9999-15`'s `mt7915.h` hunk quotes the old `mt7915_mac_enable_nf(struct mt7915_dev *dev, u8 band);` prototype where both trees have the renamed `bool ext_phy` form; `9999-10` quotes a three-tab continuation-line indent for `mt7915_amnt_dump()` where both trees use two tabs. In every one of these, pesa1234's own tree already contradicts his own `9999-*` hunk elsewhere in his stack (e.g. his `1054-…` already quotes `bool ext_phy` as context earlier). Proven by running his full series against **his own pin** `59676919` at `-F0`: it fails on these same four patches for the same reasons (his quilt build never notices, since OpenWrt's default patch invocation allows fuzz). Only context lines and `@@` hunk headers were corrected; every `+`/`-` payload line stays byte-identical to pesa's originals. Expect the same on the next sync. `9999-03` (harden-all-sta-airtime-event) now **diverges** from the import: the `skb->len` bounds check is reordered to run before the `res->sta_num` read it was meant to guard, fixing a two-byte out-of-bounds read the imported hunk left in place — a deliberate break from this row's "imported patches stay verbatim" rule, since the defect is in the patch pesa shipped, and his own `9999-13` expects the check-then-read ordering as context. New fork-local **`9999-20`** (harden-local-patch-runtime-guards) fixes three defects in patches this fork already carries: an under-counting loop in `9510`'s `mt7915_mcu_rx_bss_acq_pkt_cnt()` (a bitmap test was used as the loop *terminator*, so counting stopped at the first unset bit instead of scanning the whole bitmap), a NULL `sta` dereference in `0012`'s `mt76_tx()` warning path, and an unguarded list-head dereference in `1008`'s testmode iteration — adapted from pesa's `9999-07-…-harden-local-patch-runtime-guards` (`9a330637f4`), which has five hunks; **two** were deliberately dropped rather than imported as part of `9999-20`, not one: the `mt7915_init_vif` `-ENOSPC` unwind hunk, since upstream mt76 added the same unwind between his pin `59676919` and ours `2c84469c`, already inherited here via the `1012` re-anchor (`96c673c41e`); and his `@@ -535,9 +542,9 @@` hunk (the `sta_num`/`skb->len` reorder), folded into `9999-03` instead (see that patch's divergence, above) since `9999-03` is where the bug it fixes actually lives — the net final source for both hunks is identical to pesa's intended final state, only relocated. `9999-20` itself carries the remaining three hunks (bitmap-terminator under-count, NULL `sta` deref, unguarded list-head deref). `9999-04` was `add-edcca-bw160-support` (BW160 EDCCA in the vendor dump reply plus `edcca_compensation = 0` on the paths `1015` leaves uninitialised, from pesa's r4.9.2 `599c78e55d`) and is **replaced 2026-10-24** by pesa's `accept-edcca-sec160-attribute` rework (`69334c2ab5`, taken verbatim): the old patch grew the `MCU_EXT_CMD_EDCCA` `setting[]` from 3 to 4 bytes, but the connac2 firmware of MT7986/MT7981 takes `setting[3]`, `record_in_fw`, `region`, `thres_compensation` (8 bytes, as in the MediaTek feeds up to 25.12) — so the BW160 value landed in `record_in_fw`, the configured `-6` compensation fell off the end (the firmware read the region byte as compensation and never got it), and the 4-byte reply read returned the `fginit` byte as the BW160 threshold. The rework leaves `1015`'s MCU layout alone and keeps only the vendor-ABI side: the SEC160 attribute stays in the policies and enums because hostapd `999-003` sends it and requires it in the dump, accepted and ignored on SET, reported as 0 on GET, as the MediaTek stack does for mt7915; that commit's hostapd `mtk/0013`/`0015`/`0016`/`0020`/`0041`/`0116` churn is **not** taken, being offset noise from re-anchoring his stack onto hostapd 2.12, which this fork did independently in `dc0fb275b0`. Like the rest of this row, these are single-author driver changes with no upstream review, kept as a contiguous block (`9999-09`..`9999-16`, `9999-18`) so they can be dropped cheaply if the device misbehaves. **mac80211 ceiling (historical, now lifted):** while this fork was on backports `6.18.39`, mt76 could not go past `2c84469c` — the next three upstream commits (`d49721c205` action code moved out of per-type frame structs, `67c5f7ae25` unsolicited probe response template by link ID, `254a3442b3` FILS discovery template by link ID) need `IEEE80211_MIN_ACTION_SIZE(type)` as a macro, an un-nested `u.action.addba_req`, and the 3-argument `ieee80211_get_fils_discovery_tmpl()`. openwrt/main took backports `7.2` on 2026-08-31 (`bf44cb5fb0`), so the ceiling is gone and the pin now tracks upstream HEAD. **2026-08-31 pin bump** (`c5a3bd91` -> `6d1c6a75`, +46 upstream commits, mostly mt7925 NAN work plus several mt7915 fixes): `0020-…-add-additional-chain-signal-info` **dropped** — upstream's `c0af238844` makes the same change via the new `mt7915_band_chainmask(phy)` helper (`chainmask >> mt7915_band_chainshift(phy)`), which is our patch's computation in cleaner form. `0004-…-fix-txpower-issues` **reduced to its two `debugfs.c` hunks**: only its `mt7915/main.c` hunk was upstreamed (as `8baa3813f4`, SKU power limits after antenna change) — note `patch` reports "Reversed (or previously applied)" if ANY hunk is reversed, so check per-hunk before dropping a whole patch; dropping all of `0004` breaks `1033`, which builds on its `_len` macro. `1008-…-testmode` hunks 19/20 re-anchored onto upstream's `mt7915_band_chainmask()` refactor, **keeping** our `mt7915_tm_check_antenna()` helper: it tests `tx_antenna_mask & ~chainmask` (correct bitmask semantics) where upstream compares numerically with `>`, and logs both values on rejection. `2005-…-conditionally-hide-airtime-fairness` re-anchored for upstream's new `dev->init_wiphy = NULL;` line in `mt76_alloc_device()`. **2026-09-04 pin bump** (`6d1c6a75` -> `be5ce791`, +11 upstream commits): openwrt/main took the same pin in `a46721f04d`, so the `PKG_SOURCE_*` block is once again byte-identical to vanilla and the fork's mt76 Makefile delta reduces to the always-on `NL80211_TESTMODE` / `MAC80211_DEBUGFS` flags and the `Build/Compile` override. All **101** patches apply at `-F0` with zero fuzz; none needed re-anchoring and none became redundant. Three of the eleven matter here: `a57185c` adds the missing `napi_disable()` loop to `mt7915_stop_hardware()` before `mt7915_mcu_exit()`; `0898393` gates the bufferable-MMPDU check in `mt76_txq_schedule_pending_wcid()` on the new `MT_WCID_TX_INFO_SET` bit so frames to a departed station take the PSD path — this does **not** duplicate the fork's `1050-…-assign-DEAUTH-to-ALTX-queue`, which lives in `mt76_connac_mac.c`, fires only under `ieee80211_is_cert_mode()` and rewrites `MT_TXD0_Q_IDX` for deauth specifically, so `1050` is kept; and `d73f612` is the mt7996 twin of the fork's mt7915 `6013-…-avoid-list-corruption-on-failure-to-add-TWT`. Upstream also deleted its last mt76 patch (`100-mac80211-support-kernel-version-7.1`) in `6c315233aa`, which this fork had already removed with the import — so that deletion is no longer a fork delta. **2026-09-26 (pesa `next-r4.11.0.rss.zwdfs.mtk` check, 103 → 107, then 106 on 2026-10-06):** four taken verbatim — `9999-25` (initialise `info->band` for 802.3-offloaded frames in `mt76_txq_dequeue()`: during AP-side FT roaming a WCID's firmware rate can be unset while an offloaded skb is still queued, mt76 then falls back to `ieee80211_get_tx_rates()` with band 0, which is NULL on the 5 GHz phy — NULL deref in rate control; pesa `d72ececdf3`, reproduced by him on MT7981 and MT7986 with a dual-radio FT stress test; **dropped again 2026-10-06** in favour of the mac80211-level fix `subsys/401`, see the cherry-pick notes below), `9999-26` (Felix Fietkau's `3999d15` from the mt76 staging tree, disassoc frames to the ALTX queue like deauth; pesa `47d5cb4abd`, drops when our pin catches up), `9999-27` (run `mt76_wcid_cleanup()` before `drv->sta_remove()` so pending TX is flushed before firmware releases the WCID; pesa `78eddc2175`), `9999-28` (WLAN-index bounds check in `mt7915_mmio_wed_update_rx_stats()`, MediaTek Evelyn Tsai via pesa `4eda88370c`). Deliberately **not** taken on 2026-09-26: `9999-22` (iBF dual-PHY state — subsequently adopted on 2026-12-19 together with `9999-45` so per-PHY `itxbfen` takes effect independently per band), `9999-19` (moves `mt7915_mac_sta_poll()` from TX-free to a 5 s `mac_work` cadence; only GI and ACK-RSSI freshness would change here since airtime already comes from the MCU via `9510`, but it is unreviewed), `9999-20`/`9999-21` (CSI/testmode/coredump input hardening) and `9999-29`/`9999-30` staged zero-wait DFS (experimental per its own commit messages; it only stages 36-48 while clearing 52-64, and both radios run 116 @ 160 MHz under US). Upstream `openwrt/mt76` has no commits past `be5ce791`, so no pin bump was due. `9999-31`/`9999-32` were added 2026-10-06 from PR 24810 and the row briefly stood at 108. **2026-10-09 pin bump `be5ce791` → `467ae2e3f1`** (still mt76 HEAD on 2026-10-24, no newer upstream commit; +89 upstream mt76 commits, mostly mt7996 MLO and scan rework): PR 24810 was **closed** on 2026-10-08 because all four of its patches landed in mt76 directly (`b1bc93f953`, `20f0979088`, `8f69e214f0`, `7ff2f295a6`), so `9999-23`/`24`/`31`/`32` are dropped — the row is at **104**. Five patches needed context-only re-anchoring on the new pin, every `+`/`-` line unchanged: `1042` (LPI/duplicate mode: upstream rewrote the fixed-rate `spe_idx` block in `mt76_connac2_mac_write_txwi()` as an unconditional fill with a single-path guard, and `mt76_find_power_limits_node()` now takes and drops references on its fallback node — `beacon_dup` still widens the TXD and `mgmt_pwr_enhance` still forces `spe_idx` 0), `0002` (coredump: upstream wrapped the memdump copy in a `coredump_memdump` guard), `1008` (`mt7915_mcu_set_chan_info()`: the monitor condition grew an `offchannel` clause for the scan-DPD bypass), and `1012`/`9999-08` (upstream now publishes `dev->mt76.wcid[idx]` *before* the MCU `add_bss_info`/`add_sta` calls — the very ordering our dropped `9999-24` used to impose — so the `init_vif` split and the VoW-band hook re-anchor on the new line order; the resulting `init_vif()` is publish → add_bss → add_sta → `set_vow_band`). Still fork-only on this pin: `9999-27` (WCID cleanup before `sta_remove`), `9999-28` (WED RX-stats bounds). **2026-11-01 pin bump `467ae2e3f1` → `0936617dc529`** (+83 upstream commits: MCU response length validation across mt7915/mt7921/mt7925/mt7996, the valid flag of efuse block reads, mt7996 SCS/MSCS/MLO work, the CSA beacon uploaded once): `0007` and `1051` hook `post_channel_switch`/`event_callback` after `set_sar_specs` now that `channel_switch_beacon` is gone and `0009` drops its hunk for that function (all three pesa's re-anchors, payload unchanged), `0013` quotes the new `host_txd` local of `mt7996_tx_prepare_skb()`, `0018` drops its `MCU_EXT_CMD_SET_QOS_MAP` enum (upstream defines it), `9999-11` drops its own response length check in `mt7915_mcu_get_chan_mib_info()` (upstream's sits in the same place). **2026-11-08: `0000_001`–`0000_004` dropped** (106 → **102**), following pesa's `0cf602a2c7` of 2026-10-28. The four were Felix Fietkau's August-2024 mt76 testing-branch series (load the efuse into the `otp` debugfs blob, copy the chip's cal-free efuse bytes over the flash EEPROM, extend the tables to MT7981, plus a local fix for the `mt7915_mcu_get_eeprom()` argument swap the series itself made); it never reached `openwrt/mt76` master (upstream landed the same idea for mt7996 and mt7615 only) and `0000_001` needed a hand rebase at every upstream EEPROM change with no reference copy left. Measured on both units before dropping (debugfs `eeprom` vs the factory partition vs debugfs `otp`): on the GL-MT6000 the merge is a byte-level no-op, on the OpenWrt One it only fills efuse bytes `0x9b0`–`0x9b7` of the A-die FT area, which the factory data and every upstream build leave at zero — the same result pesa measured on a GL-MT3000. `1008` goes back to upstream's `mt7915_mcu_get_eeprom(dev, offset, buf)` order (two lines), `1016` takes pesa's `mt7915_eeprom_load()` hunk (sets `FLASH_MODE`/`EFUSE_MODE` in upstream's flash/efuse branches) and loses its blank-line hunk inside the removed cal-free function; `1039` and everything else apply unchanged, headers refreshed. Only loss: the `otp` debugfs blob on flash-mode boards. **2026-11-21 pin bump `0936617dc529` → `281d2406019b`** (+114 upstream commits: mt7915 MIB baseline reload, TWT list/reset/mutex fixes, reset cleanup, wmac clock-leak fix): vanilla `100` (`mt76x02` mac_work restart) and `101` (`mt76x2u` 3 kB A-MSDU) dropped as merged upstream in `281d2406019b` (102 → 100); `2016` drops its `mt7915/debugfs.c` hunks (merged upstream in `8db5c6ac4c`, keeping `mcu.c`); `0012`, `1001` (`mt7915_mac_sta_remove` `int i;`), `1011`, and `1040` (`mt7915_run` `counter_reset`) re-anchored with zero payload change and headers refreshed. Added **`9999-32`** (`keep-vow-atf-across-restart`, 100 → 101, from pesa `next-r4.14.1.rss.mtk` `b93ac4e903`): sets `dev->vow_atf_en = !is_mt7915(&dev->mt76)` once in `mt7915_register_device()` instead of forcing it back to `true` in `mt7915_vow_init()` on firmware restart. **2026-11-28 pin bump `281d2406019b` → `10be1829783c`** (+134 upstream commits: `MT76_MCU_CMD_READ` & full reset on lost state commands across L1 SER, group RX PN replay checks, firmware log reload persistence, locked `mt7915_reset()`, `mt76_sta_teardown()` split, unsolicited `WA_TX_STAT`, `STA_REC_HT` SMPS mode): adapted `1000` (`mt7915_mcu_fw_debug_set()` + group RX PN init, keeping our `0018` context), `1008`/`9510` (unsolicited event list), `1028`/`1037` (locked `mt7915_reset()` + L1 abort path), `0013` (`set_hw_init_done()`), `0022`/`9999-13` (`MT_WCID_FLAG_PS`), `9999-27` (`mt76_sta_teardown()`), and `9903` (moved `mt7915_mcu_get_mmps_mode()`, now covering `STA_REC_HT`), with `0018`/`1012` payloads unchanged; from pesa `next-r4.14.1.rss.mtk` (`59e871deb1`), dropped `1034` (`HOST_BROADCAST_PS_BUFFERING`, `77f1a9b61a` — `mt7915` never calls `ieee80211_get_buffered_bc()` and upstream omits the flag) and added **`9999-33`** (`update-the-bandwidth-after-a-channel-switch`, `397437da3a`, resending `BSS_INFO_RF_CH`, `STA_REC_BF` and `rate_ctrl` in `mt7915_post_channel_switch()` like MediaTek's `mt7996` `3b11a2351769`, paired with `mac80211` `mtk/9999-03`) and **`9999-34`** (`mark-the-periodic-airtime-and-scs-commands-as-reads`, `59e871deb1`, setting `MT76_MCU_CMD_READ` on `9510`'s 500 ms `GET_ALL_STA_STATS` and `1040`'s 1 s `SCS_FEATURE_CTRL` stats so periodic polling during `MT76_MCU_RESET` does not escalate an L1 SER into a full reset; net `101 - 1 + 2 =` **102** patches). **2026-12-05 (`pesa1234` `next-r4.14.1.rss.mtk` `18acd0c63f`, 102 → 108):** six OddBlueDog patches ported — **`9999-35`** (`release-expired-reorder-frames-when-the-timeout-is-reached`, `c2b41e5754`, using `time_before32` in `agg-rx.c` so `reorder_work` running on the expiry jiffy at `HZ=100` releases frames at 100 ms BE / 40 ms VO-VI instead of waiting a second full timeout), **`9999-36`** (`re-arm-the-reorder-timer-for-the-time-left`, `545afd79bd`, re-arming `reorder_work` for the oldest remaining frame's `left` jiffies like `mac80211`'s reorder timer), **`9999-37`** (`connac-keep-a-VHT-station-s-short-GI-across-tx-statuses`, `2f52534a1f`, preserving `RATE_INFO_FLAGS_SHORT_GI` from `wcid->rate` for VHT in `mt76_connac2_mac_fill_txs()` to match HT, HE and upstream `mt7996/mac.c` under `0022` per-PPDU TXS), **`9999-38`** (`count-consumed-rx-events-against-the-NAPI-budget`, `e8e888ac55`, counting `rx_check`-consumed `tx-free` and `txs` buffers toward `done` in `mt76_dma_rx_process()` so WA event rings refill every 64 events), **`9999-39`** (`keep-txqs-scheduled-while-a-reset-or-off-channel-time-skips-them`, `0315e6f2b3`, returning popped TXQs via `ieee80211_return_txq()` during `MT76_RESET` or `phy->offchannel`, verified safe on `mt7915`'s separate per-band `ieee80211_hw` + `2005` `list_add_tail`), and **`9999-40`** (`don-t-schedule-the-main-phy-twice-per-tx-worker-run`, `e20d40344c`, skipping `phy == &dev->phy` in `mt76_tx_worker_run()`'s `dev->phys[]` loop). **2026-12-12 pin bump `10be1829783c` → `d51a5f8f10cf` (`2026-12-09` pending, 108 → 104):** +221 upstream commits (aligned with vanilla); dropped 4 upstreamed patches (`2016-…-fix-key-used-after-free` via `58141714b956`, `9001` txq memory limit via `14f7882a5970` + `wifi-scripts` `e04d3e78bf`, `9999-26` disassoc queue via `77c0a0a8a2fd`, and `9999-32` keep `vow_atf` across restart via `bba32f503e53`); adapted `1052` to preserve `mvif->cntdwn` across `memset` in `mt7915_init_vif()` (`afa305e277`), `0009` (`add_beacon` countdown call site from `962f3a76edce`), `1012`/`9999-08`, `9510` (dropped upstreamed `UNI_PER_STA_INFO_TAG`), `9999-07`, and `9999-11` (keeping upstream `c8814b591048` negative `cc_tx` step clamp before `cc_busy` under `!chan_switch`), with context re-anchors on shifted MTK patches; dropped `9903-mt76-ignore-dynamic-SMPS` (`11ad3f8986`) restoring upstream `MCU_MMPS_DYNAMIC` RTS wake so dynamic-SMPS clients get multi-stream rates; and added **`9999-41`** (`keep-the-EDCCA-settings-across-channel-changes`, `a51585fcd7`) so hostapd-configured EDCCA mode, compensation, and thresholds persist in `mt7915_phy` and re-apply across channel/ZWDFS switches. **2026-12-19 pin bump `d51a5f8f10cf` → `8ff5a5a13ace` (`2026-12-17`, 104 → 107):** dropped 2 upstreamed patches (`9602` via `mt76_rx_token_release_addr()` and `9999-05` sta-poll UAF); adapted 11 patches (`0013`, `0022` gating PPDU TXS BA session start on `mtk_wed_device_active()`, `1008` setting EEPROM mode in `mt7915_register_device()` while keeping `mt7915_tm_check_antenna()`, `1012` retaining `mvif->mt76.wcid`, `1028`, `1042`, `9510`/`9999-12` resetting airtime baseline in the MCU event on WTBL move, `9999-13`, `9999-15`, and `9999-33` calling upstream `mt7915_mcu_update_bss_rfch()`) + `9999-08`; and ported five items from pesa `next-r5.0.0.rss.sfo-sqm.mtk` — `9999-41` update (`b8be490d8e`: save and restore firmware native EDCCA thresholds on radio stop without requiring a reboot when reverting to `auto`), **`9999-42`** (`e29873af0f` + `fe5f1cf45c`: 1 s `MCU_EXT_QUERY(GET_TX_STAT)` `MCU_GET_TX_RATE` query reporting TX short/long GI accurately to `iw`/AQL with full-reset list drain, adapted for `mt7915.h` without `9999-31`), **`9999-43`** (`641be03c4b`: fix TX retry/failure counting under PPDU TXS + WED using `TX_FREE` drop flag + v3 retry count), **`9999-46`** (`9cd3b66ac7`: set `ra->gband_256 = 1` for 2.4 GHz `vendor_vht` STAs advertising VHT MCS 8/9, paired with `mac80211` `mtk/9999-07`), and **`9999-22` + `9999-45`** (`1a00df8ba2`: track `ibf_phy_mask` per PHY and fill `sta_bfer_tlv` / debugfs / vendor dump per PHY). **2026-12-26:** ported from pesa `next-r5.0.0.rss.sfo-sqm.mtk` (`8c4a08e69f`) — `9510` keeps upstream's `UNI_ALL_STA_TXRX_AIR_TIME` enum name (`8c4a08e69f`, avoiding `mt7996` build breakage), and **`9999-50`** (`dcc67214e1`) switches `mt7915_phy_get_nf()` to `DIV_ROUND_CLOSEST(sum, n)` to round the survey noise floor to the nearest dBm. **2027-01-02:** ported **`9999-51`** (`report-the-antenna-mask-as-configured-antennas`, from pesa `next-r5.0.1.rss.sfo-sqm.mtk`) so single-band PHYs report `antenna_mask` instead of the chip-wide `chainmask` while preserving `chainmask` for multi-radio `mt7996` wiphys. See the `vow_atf` runtime note below | pesa1234 `next-r4.8.3.rss.mtk` (patches only; source pin on upstream `openwrt/mt76`, **not** a fork); `9999-09..16`/`18`/`20` and the `9999-03`/`9999-04` deltas are from `next-r4.9.2.rss.mtk` (2026-08-30; `9999-04` replaced by the `next-r4.12.0.rss.mtk` rework on 2026-10-24); `9999-41` (`a51585fcd7`) and `9903` drop from `next-r4.20.0.rss.sfo-mq.mtk`; `9999-41` restore (`b8be490d8e`), `9999-22`/`42`/`43`/`45`/`46`/`50` from `next-r5.0.0.rss.sfo-sqm.mtk`; `9999-51` from `next-r5.0.1.rss.sfo-sqm.mtk` | MediaTek `mtk-openwrt-feeds` mt7915/WiFi-6 set (`autobuild/autobuild_5.4_mac80211_release/.../mt76/patches` including `0001` TX GI base; `9999-43` based on Chad Monroe `cmonroe/feed-wifi-master` `9012`/`0016`) |
| **iwinfo** | 1 patch `patches/0001-nl80211-add-support-for-QAM-256-in-2.4GHz-802.11n` | pesa1234 `next-r4.8.3.rss.mtk` | **pesa-original** (the MTK feed has no iwinfo patches) |
| **wifi-scripts** | EDCCA + `vendor_vht` + iBF/eBF (`itxbfen`/`etxbfen`) config glue **ported into the ucode pipeline** (`files-ucode/usr/share/ucode/wifi/hostapd.uc` + new options in `files-ucode/usr/share/schema/wireless.wifi-device.json`). Since 2026-12-12 (`c5a6aba0af`), `hostapd.uc` emits only `edcca_enable` when `/etc/config/advanced` `@edcca[0]` has no custom options (or uses profile `auto`/`default`), letting MediaTek firmware retain its native per-band thresholds and hostapd its default compensation (`-6`). A new `vow_atf` per-radio boolean (2026-08-30) is wired into `files-ucode/lib/netifd/wireless/mac80211.sh`'s `setup_phy()`, writing `/sys/kernel/debug/ieee80211/<phy>/mt76/vow_atf` at radio bring-up when set (schema addition in the same `wireless.wifi-device.json`) — see the `vow_atf` runtime note below | pesa1234 had the EDCCA/`vendor_vht`/iBF-eBF glue only in the **shell** variant (`files/`), inert under `CONFIG_WIFI_SCRIPTS_UCODE=y`; re-implemented here for ucode. `vow_atf` has no pesa ucode/shell equivalent — it replaces the runtime ATF handling in his `advanced_setup` init.d script, which this fork does not carry (see below) | pesa-original (not in the MTK feed, which carries these only as hostapd C patches) |

Notes:
- Imported patches apply cleanly on backports 6.18.26 and build `kmod-mac80211` /
  `kmod-cfg80211` for `mediatek/filogic`.
- Everything else under `package/kernel/mac80211/patches/` is unchanged from vanilla;
  the `mtk/` directory is the only addition.
- The feed's default `unified/.../25.12/` profile targets mt7996 / WiFi-7 and is **not**
  used here; the GL-MT6000 uses the mt7915 / WiFi-6 patch set.
- Vanilla `hack-6.18/660-fq_codel_defaults` is **dropped** (2026-07-24): it caps
  fq_codel `memory_limit` at 4 MB on non-x86_64 for small-RAM devices; both targets
  have 1 GB RAM, so the kernel's 32 MB default is kept. On future rebases an
  upstream refresh of this patch shows up as a modify/delete conflict — resolve by
  keeping the deletion.

### Cherry-picked upstream fixes (on top of the pesa import)

A few upstream OpenWrt changes are cherry-picked on top of the MTK import above:

- **hostapd** — `999-ft-defer-PTK-installation-for-unassociated-AP-clients`
  (PR 26652, head `abf2d6e3fe`, renumbered 2026-12-12 from `928` after
  vanilla `988`/`999` MLD patches on `2026-12-03`; backporting Giuseppe
  Piscitelli's 2026-10-18 hostap patch): skips the pre-association FT PTK
  install in `wpa_ft_install_ptk()` on drivers with full AP client state
  (including the PMF `ap_sta_re_add()` path, while keeping early install for
  EPP peers), letting hostapd's `WPA_ASSOC_FT` retry install the key once
  the station is associated. Replaces the closed mac80211 PR 23181
  (`subsys/400`) and companion hostapd `022` patch dropped on 2026-11-21.
  Vanilla `hostapd/Makefile` is kept at `PKG_RELEASE:=6`, and the `wpa_auth.h`
  comment hunk is omitted (matching `abf2d6e3fe`), so the pick carries only
  the two-file patch; expect `rebase --skip` at merge.
- **kernel bumps and the two netfilter fixes** — **PR 24800 MERGED
  2026-09-16**, so every commit this fork carried from it is gone: the
  `.45`–`.49` picks and the `699` flowtable fix auto-dropped, and the
  `.50`, `.46` and fork-local `.51` bumps were skipped at the rebase
  because vanilla had already moved past them to **6.18.52**. The
  `xt_FLOWOFFLOAD` ifindex fix merged too and its `650` is now vanilla's.
  Nothing from that PR remains as a fork delta. One consequence needed
  fixing: upstream's `650` restructured the forward-path guard from a
  single conjunction into two independent tests, and `652` (xfrm-encap,
  which replaces that guard) was anchored to the old form and failed
  outright. `652` is re-anchored — see the commit for why the conjunction
  was *not* a fork delta despite looking like one.
- **kernel 6.18.60** — vanilla bumped `.56`–`.60` itself (2026-10-25/30), so
  the four PR 25925 picks (`.56`, `.57`, `kmod-crypto-krb5`, `.58`) were dropped
  at the 2026-11-01 rebase; `kmod-crypto-krb5` exists upstream in another form.
  What stable `.56`–`.60` changed under the fork patches, and how the fork
  follows: (1) `nf_flow_table_path.c` rewrote the `DEV_PATH_BR_VLAN_UNTAG`
  bail-out (vanilla's `706-03` carries the re-anchor now); (2) `mtk_eth_soc.c`
  probe allocates the dummy device and its NAPI contexts **before**
  registering the netdevs and deletes them on the error path — what pesa's
  `999-9910` did, so `9910` is cut down to the RSS-aware `mtk_napi_del()`
  (rx rings 1–3 from `2711`) on the error path and in `mtk_remove()`, and
  `2711`/`2719` follow the moved block; (3) `NF_FLOW_HW_PENDING` became
  `NF_FLOW_PENDING` and the GC skips pending flows (offset-only here); (4)
  `nf_conntrack_bridge.c` reads the IPv6 length through
  `skb_ipv6_payload_len()`, quoted as context by `675-02` (`.59`/`.60`). The
  mt7530 backports `721-03..07` are still absent from stable and vanilla.
- **linux-firmware 20260910** — **PR 25125 MERGED 2026-09-12**; the pick
  auto-dropped at the next rebase and this is no longer a fork delta.
  Recorded only because the finding still holds: of that package this
  fork installs just `eip197-mini-firmware` and `mt7986-wo-firmware`,
  and all 13 files they install were byte-identical across the bump. Taken for
  currency, **not** for any behavioural change: this fork ships only
  `eip197-mini-firmware` and `mt7986-wo-firmware` out of that package,
  and all 13 files those install (`inside-secure/eip197_minifw/{ifpp,
  ipue}.bin` and `mediatek/mt7986_*` including `mt7986_wo_0.bin` /
  `mt7986_wo_1.bin`) are **byte-identical** across the two releases —
  verified by extracting both tarballs and comparing hashes. The 65
  upstream changes in the range are Cirrus, Qualcomm, AMD, Intel,
  ath12k and MT7925 firmware, none of which is installed here.
  `PKG_HASH` re-verified locally against a fresh download.
- **bridge FDB roaming flow teardown** (MediaTek official feed 25.12,
  `999-ppe-08-mtk_ppe-add-roaming-handler.patch`, carried here verbatim as
  `pending-6.18/736-14-netfilter-nf_flow_table-teardown-flows-on-bridge-FDB-roaming`)
  — a `SWITCHDEV_FDB_DEL_TO_DEVICE` notifier in `nf_flow_table_core.c` that
  tears down every `XMIT_DIRECT` flow whose destination MAC just roamed
  between bridge ports, so the flow is rebuilt for the new port instead of
  stalling for 30+ s until it expires. Authored by Bo-Cun Chen (MediaTek),
  v3, based on Chad Monroe's SmartRG patch; the feed filename is v1 history
  (it began as a `mtk_ppe` handler and became a netfilter-core notifier by
  v3). **Replaced this fork's `hack-6.18/291` (Eric Woudstra) on
  2026-09-11** — the two are the same mechanism at the same hook points and
  cannot coexist. The material gain is on WED: `291` only expedited the GC
  (`mod_delayed_work(gc, 0)`) and returned while the stale PPE entry could
  still exist; this one does `flush_delayed_work(gc)` +
  `nf_flow_table_offload_flush()` and does not return until the hardware
  destroy has completed. It also skips flows already marked
  `NF_FLOW_TEARDOWN`, filters local/multicast/bridge-master FDB entries,
  scopes by netns, is `CONFIG_NET_SWITCHDEV`-guarded, and carries
  `pr_debug` tracing that `CONFIG_KERNEL_DYNAMIC_DEBUG` can switch on. What
  was given up is `291`'s ifindex + `bridge_vid` match precision (this one
  matches on MAC alone) — irrelevant on a single-bridge network, where the
  worst case is an extra flow rebuild. Two facts decided the swap: pesa1234,
  the source of our `291` (his `next-r4.8.2.rss.mtk`), has himself dropped
  `291` for this patch; and the lock ordering was checked rather than
  trusted — `flowtable_lock` is only ever taken in init/free/cleanup, never
  on the GC or offload workqueues the handler flushes, so flushing under
  the mutex cannot deadlock. Sourced from the official feed rather than
  pesa's `709` copy for two reasons: provenance, and mechanics — the
  official file anchors on `flow_offload_teardown_by_tuple` (our `736-12`)
  and applies to this tree at zero fuzz, while pesa's is re-anchored for a
  tree without `736-12` and fails there. **It must sort after `736-12`**
  for the same reason, hence `736-14` rather than pesa's `709` (`736-13` is
  left free so it never aliases danpawlik's declined `teardown_by_eth`).
  Applying it before `hack-6.18/290` and `650` shifted their anchors;
  refreshed, hunk headers only. The same-AP-reconnect gap noted against
  `736-13` is unchanged — this, like `291`, needs an FDB delete event.
- **flowtable forward-path fix** — **PR 25679 MERGED 2026-10-23** (vanilla
  `2d7e2a4ae6`, with the `xt_FLOWOFFLOAD.c` hunk count corrected to 734, so
  the truncation this fork had to fix in its pick is gone); the pick auto-dropped
  at the 2026-11-01 rebase and the fork's `650` is vanilla's again plus the
  two-line `DEV_PATH_BR_VLAN_KEEP_HW` case (declared 736). What the pick left
  behind stays: the xfrm encap patch is **renumbered `676-05` → `709`** so it
  applies after upstream's `708` (which adds its bridge-path fields inside the
  same DIRECT block), `hack-6.18/290` (`bridge_vid`) is **dropped** (no consumer
  since `291` went, `708` tracks the bridge VLAN itself), and `736-12`'s
  prototype and `736-14`'s include sit a few lines away from `650`'s hunks so
  vanilla's `650` applies at zero fuzz. **`708` overlaps `736-14`:** upstream's
  patch checks the FDB entry from the flowtable GC (every second,
  `fdb_valid_dst` through the new `nf_br_utils_hook`) and tears the flow down
  when the entry points to another port; `736-14` reacts to the switchdev
  `FDB_DEL_TO_DEVICE` event immediately and flushes the hardware entry
  synchronously. They coexist (different hooks, same teardown) and both are
  carried (user decision 2026-10-24). Upstream has since also added pending
  `642` (`br_switchdev_fdb_find_port()`, an RCU lookup for switchdev drivers
  that handle FDB events from a workqueue) and `643` (DSA host-FDB refcount
  fix when a bridge entry roams), `708-…-carry-a-priority-into-the-offload`
  (`meta priority set` reaches the fast path and `FLOW_ACTION_PRIORITY`; mtk
  and airoha ignore it) and `709-…-advertise-the-vlan-match-in-used_keys` —
  none of them touches `736-14`'s hook, and our `709` (xfrm encap) sorts after
  upstream's `709` by name, no collision.
- **bridge flow offload** (PR 24038, 12-commit series) — `nft_flow_offload`
  bridge fastpath: generic `pending-6.18/675-*` patches, `kmod-nf-conntrack-bridge`
  (added to filogic default packages), firewall4 bridge-flowtable support, and a
  filogic hotplug script reloading the firewall on bridge-port add. Local note:
  the series' refresh of `hack-6.18/650-…xt_FLOWOFFLOAD…` supersedes this fork's
  offset-only tweaks to the same file (PR side taken). Rebased 2026-07-25 over
  the 6.18.40 flowtable path-discovery split (path code moved to
  `net/netfilter/nf_flow_table_path.c`): `675-03/04/12` + `hack-6.18/290`
  retargeted to the new file, `675-10` split (bridge path builder +
  `if_vlan.h` include in `nf_flow_table_path.c`, eval hunks stay in
  `nft_flow_offload.c`) — carried in the "restore fork flowtable stack" commit
  on top of the verbatim PR 24419 kernel-bump pick. PR 24038's v3 (head `c33c99717d`,
  2026-08-03) renumbers the series to `675-01..14` and rebases it onto the same
  6.18.40 path-discovery split; re-diffed 2026-08-02, the union payload differs
  by only ~22 lines. The fork deliberately keeps danpawlik's hardening
  (`683ef23b4d`: 802.1AD-aware encap proto recording where the PR hardcodes
  `ETH_P_8021Q`, plus the `hw_outdev` NULL guard) and the MTK-feed `736-11`
  thoff fix, which computes `thoff` from the IP header where the PR simply
  bails (`675-04` updated 2026-12-05 for kernel 6.18.66's
  `BR_VLFLAG_TAGGING_BY_SWITCHDEV` in `br_vlan.c`; 2026-12-19: synced
  PR 24038 `675-04` encap-overflow guard `65af4a6c58` and adapted `675-02`
  to Linux 6.18.68 `nf_ct_bridge_pre()`). Expect those files to
  conflict when the PR merges; keep the fork versions.
- **firewall4 bridge-offload hardening** (originally danpawlik devel branch,
  commit `683ef23b4d`, tag `danpawlik-firewall4-bridge-hardening`; updated
  2026-11-21 to PR 24038 head `5df179eee9` / `8c3d6274d3`): drops the redundant
  `KernelPackage/nf-conntrack-bridge` (`nf_conntrack_bridge.ko` is already
  shipped by `kmod-nft-bridge`, restoring `netfilter.mk` to vanilla) and
  switches `filogic` and `an7581` `DEFAULT_PACKAGES` to `kmod-nft-bridge`;
  pulls `002-harden-bridge-offload-lifecycle.patch` (recursive bridge-port
  resolution from `zone.related_physdevs`, independent bridge HW-offload probe
  with SW fallback, `table bridge fw4` cleanup on `fw4 stop`, and the
  queued/locked `50-fw4-bridge-reload` hotplug script) while dropping our old
  `files/etc/hotplug.d/net/50-fw4-bridge-reload` and restoring
  `firewall4/Makefile` to vanilla (`diffconfig.mt6000` and
  `diffconfig.openwrtone` select `kmod-nft-bridge` and `kmod-nft-netdev`).
  Keeps danpawlik's `hw_outdev` NULL guard and 802.1AD encap recording in
  `675-10`/`675-12`.
- **PPE/WED fixes port** (selective, from danpawlik devel commit `16dd825f5e`,
  tag `danpawlik-ppe-wed-port`, originally for BPI-R4/MT7988) — taken: `736-06…11` (PPE MIB-cache enable fix,
  aging-time alignment, cache preserved-line lock, rhashtable leak fix,
  nft_flow_offload thoff fix; `736-06` is netsys_v3-gated no-op), mediatek `947`
  (WED v2 token-FIFO depth fix in txbm reset) and `954` (WED SER fixes: inverted
  `wdma_rx_reset` ring-skip, hwrro double-free). **Not taken:** RSS `950/951`
  (duplicate of pesa `999-2710/2711`), PPPQ QoS `952/953` (netsys_v3-only),
  `731` forced-reset (defaults auto-SER off), mt76 mt7996 MLD fix (already in
  the mt76 pin).
- **xfrm/IPsec offload chain** (adopted 2026-07-25 from danpawlik's branch, MTK
  feed 25.12 originals `999-crypto-04/05` + `999-ppe-07/29/30/31/32`; dan's
  copies verified against the feed — his only deltas are an `IS_BUILTIN` guard,
  a switch `default`, the self-contained `TPORT_EIP197_QDMA` define, the proper
  `dst_xfrm()` accessor and typo fixes): hack `652` + pending
  `676-03/05` + `736-12` + mediatek `948`. `676-05`/`652` are the only
  live behavior change (forward-path resolution now also runs for XFRM flows;
  since PR 25679 that call is best-effort for XFRM while NEIGH flows bail out
  on failure, see that entry);
  the rest is inline-IPsec groundwork that stays **dormant** — nothing
  registers `mtk_flow_offload_get_cdrt` (needs the feed's EIP-197 inline
  driver, MT7988-class), and `948`'s teardown call compiles out with
  `nf_flow_table=m`. Dan's `676-01/02` (feed `999-crypto-04/05`, xfrm
  packet-mode core changes) were taken 2026-07-25 and **dropped again
  2026-07-26** before ever shipping: they are only exercised by an EIP-197
  inline driver (`NETIF_F_HW_ESP` packet offload) that cannot exist on our
  EIP-97 SoCs, and crypto-04 unconditionally relaxes FWD-direction xfrm
  policy template checks — undesirable on a software-IPsec server (melee/
  nebula run strongswan as IKEv2 client+server). Companion: mediatek
  `402-crypto-inside-secure-avoid-rcu-stall`
  (feed `999-crypto-03`, unmodified) — generic safexcel result-path fix
  (per-request `local_bh` churn + unbounded overflow re-loop) relevant once
  `kmod-crypto-hw-safexcel` accelerates ESP on the EIP-97; the feed's
  `999-crypto-01` (EIP-197 minifw/clock-force, MT7988-class — the fix for the
  AES-GCM drops in upstream issue 21310 on BPi-R4) is **not taken**: its paths
  are inert on EIP-97 and it renames the EIP197 firmware dir for other boards.
- **upstream WED and flow-priority series (2026-11-01 sync)** — vanilla
  added Felix's `797-00..02` (cfg80211 flow key, `mtk_eth_soc` queries the
  wireless driver for the TID of a flow and reports idle time, with mt76 and
  mac80211 counterparts in `subsys/431..450`, `483` and mt76 `238538d`), the
  `mtk_wed` fixes `793-01..04`, `794`, `798`, `799` and backport `735`. Four
  fork patches moved for them: `736-09` and `736-10` are **renumbered
  `797-91`/`797-92`** so they apply after `797-01`, which factors the hardware
  unbind of `__mtk_foe_entry_clear()` into `__mtk_foe_entry_unbind()` (the
  BIND-state check before the cache clear now lives there) and quotes the
  two-argument `mtk_eth_offload_init()` prototype as context; `948` and `2711`
  follow `797-01`'s new includes, `struct mtk_flow_match` and the
  five-argument `mtk_ppe_check_skb()`; `954` keeps only its
  `mtk_wed_reset_dma()` and `mtk_wed_dma_enable()` hunks (the rx wdma reset
  condition and the single hw_rro buffer free are `793-02` and `798` now);
  `999-9913` is **dropped** (`793-03` frees the rings at detach without its
  leak) and `999-9914` is pesa's rebase on `793-04` (`2ff48c3708`: keeps the
  rx wdma loop removal and the `tx_wdma[0]` setup for non-DBDC MT7986, leaves
  out the `MTK_WED_RING_CONFIGURED` flag only `9913` set). `737-10` and
  `795-02` went back to vanilla's bytes; they had only drifted to the old
  order.
- **2026-11-07 sync** — 210 vanilla commits (`291615b083` → `85e54359cf`),
  kernel 6.18.60 and the mt76 pin `0936617d` unchanged (openwrt/mt76 HEAD is
  still the pin). The rebase replayed all 155 fork commits without a conflict
  and the fork payload is byte-identical before and after. Upstream's Motorcomm
  YT921x/YT922x DSA series (`967-*`, with the PPE changes `967-41`, `967-43`,
  `967-44`, `967-53`) and the DSA bridge hooks `644`/`645` landed around this
  fork's PPE stack; only `948`'s hunk headers moved. The vanilla flowtable
  patches whose headers drift under our stack (`650`, `700`, `708`, `721`,
  `731`, `967-43/44/53`) are kept at vanilla's bytes as before. PR 23181 and
  PR 24038 heads unchanged.
- **mt7530 switch hardening** (2026-10-24, from pesa `next-r4.12.0.rss.mtk`
  `1d6876830d`, who took them from mtk-openwrt-feeds `c24f2ab02`; five upstream
  net-next commits by Daniel Golle, `backport-6.18/721-03..07`, verbatim,
  zero fuzz): error out on failed reads in the ATC/VTCR command polling
  (v7.2, `ed9adac35b8f`), check `bus->read()` in `core_rmw()`, check the
  `CORE_PLL_GROUP4` access in `mt7531_setup()`, check the command-register
  writes in the FDB and VLAN commands, and serialise the regmap IRQ chip
  against the other users of the unlocked switch regmap (v7.3,
  `573d6e3afe3d`, `1ae63b018d3d`, `f67b0bae07fe`, `dd52b3df25ed`). The last
  one is the one that matters here: GL-MT6000 has the MT7531 interrupt line
  wired up, so the IRQ chip's mask sync raced the other regmap users.
  **2026-11-21:** `721-04` (`core_rmw`) and `721-05` (`CORE_PLL_GROUP4`)
  dropped as merged in kernel 6.18.64; **2026-12-19:** `721-03`
  (ATC/VTCR polling) dropped as merged in vanilla `b814fe75f9`; `721-06`
  and `721-07` remain carried until stable/vanilla picks them up. The same check brought
  `999-9925` (kernel/target row), the `9999-04` EDCCA rework (mt76 row) and
  hostapd `mtk/999-005` (hostapd row).
- **2026-11-21 sync & pesa1234 `next-r4.14.1.rss.mtk` check** — 328 vanilla
  commits (`85e54359cf` → `e91b8b7413`), kernel **6.18.60 → 6.18.64**,
  `firewall4` → `2026-11-08` (`3722eadc`), and default toolchain switched to
  **GCC 15.3.0** (`fd3b9d4678`). All 159 fork commits replayed without a
  conflict (diff-of-diffs byte-identical at 39,815 payload lines). Dropped
  `721-04`/`05` (merged in 6.18.64) and refreshed 7 fork-owned kernel patches
  header-only (`721-03/06/07`, `947`, `954`, `999-9914/9918`), keeping drifted
  vanilla patches at vanilla bytes. Bumped `mt76` to upstream HEAD
  `281d2406019b` (2026-11-20, 101 patches, zero fuzz). Dropped closed PR 23181
  + companion hostapd `022`, cherry-picked PR 26652 (`hostapd` `896`), and
  synced PR 24038 (`5df179eee9`) `firewall4` lifecycle hardening +
  `kmod-nft-bridge` packaging. From pesa1234 `next-r4.14.1.rss.mtk` (tip
  `3fb8782062`): ported `b93ac4e903`
  (`mt76` `9999-32` keep `vow_atf` across restart) and `b5c25dfe67` (`hostapd`
  `611` BSS-TM-QUERY NULL fix); skipped `7311d2663a`
  (`IEEE80211_HW_DEFERRED_AIRTIME_REPORT`, unvalidated on MT7981),
  `f913990439` (ZWDFS background CAC link freq), and three `advanced_setup`
  commits.
- **2026-11-28 sync & pesa1234 `next-r4.14.1.rss.mtk` check** — 93 vanilla
  commits (`e91b8b7413` → `5fb8f35f60`), kernel `6.18.64` unchanged,
  `linux-firmware` → `20261124`, `libubox` → `2026-11-27`, `hostapd` gained
  upstream `927` (`ft_psk_generate_local` VLAN ID) and ubus client security
  reporting (`PKG_RELEASE` 9), and `wifi-scripts` `mac80211.sh` fixed
  `basic_rates` fallback (`088e490be1`). All 169 fork commits replayed without
  a conflict (diff-of-diffs byte-identical at 39,901 payload lines; zero fuzz
  across all kernel, `mac80211`, `hostapd` and `firewall4` stacks; `ucode`
  bytecode verified). Bumped `mt76` to upstream HEAD `10be1829783c`
  (2026-11-27, +134 commits). Synced PR 26652 (`896` → `928`, `ed667b96f5`);
  PR 24038 unchanged (`5df179eee9`). From pesa1234 `next-r4.14.1.rss.mtk`
  (`3fb8782062` → `59e871deb1`): ported all four new non-rebase changes —
  `c4ef3ae060` (`mac80211` `mtk/9999-03` beacon oper pointers across CSA /
  color change), `397437da3a` (`mt76` `9999-33` post-CSA BSS/STA bandwidth
  update), `77f1a9b61a` (drop `mt76` `1034` `HOST_BROADCAST_PS_BUFFERING`),
  and `59e871deb1` (`mt76` `9999-34` `MT76_MCU_CMD_READ` on periodic airtime
  and SCS stats commands; `mt76` total **102** patches, `mac80211/mtk` **23**
  patches, all strict `-F0`).
- **2026-12-05 sync & pesa1234 `next-r4.14.1.rss.mtk` check** — 120 vanilla
  commits (`5fb8f35f60` → `60c7bca644`), kernel **6.18.64 → 6.18.66**
  (upstream dropped `mtk_wed` `793-01..04` as merged in stable), GCC 15.3.0
  `ext-dce` backports (PR126426 / PR127367), and `wifi-scripts` `PKG_RELEASE` 6
  (`c0ed13f6e0`, WPA-Enterprise/PPSK `FT_KEY_CANT_BE_DERIVED` fix). All 176 fork
  commits replayed without conflict (diff-of-diffs exact at 40,194 payload
  lines; `ucode` bytecode and JSON schemas verified). Updated `675-04` for
  6.18.66's `BR_VLFLAG_TAGGING_BY_SWITCHDEV` in `net/bridge/br_vlan.c`, and
  refreshed `999-9999-usb-power-control` (`<linux/string.h>`, pesa `3f8329be05`)
  and `736-14` (+1 line offset in `nf_flow_table_core.c`). `mt76` pin unchanged
  at `10be1829783c` (still upstream HEAD); PR 26652 (`21b085aade`, `928`
  byte-identical) and PR 24038 (`5df179eee9`) unchanged. From pesa1234
  `next-r4.14.1.rss.mtk` (`59e871deb1` → `18acd0c63f`): ported six wireless
  items from OddBlueDog / MilkFlint — `402a17ebf7` (`mac80211` `mtk/9999-05`
  repeated ADDBA request timeout check, `mac80211/mtk` **24** patches) and
  `c2b41e5754` / `545afd79bd` / `2f52534a1f` / `e8e888ac55` / `0315e6f2b3` /
  `e20d40344c` (`mt76` `9999-35..40`: RX reorder expiry boundary & remaining
  time re-arm, VHT short-GI preservation across PPDU TXS, `rx_check` NAPI
  budget accounting, TXQ return across reset/off-channel, and skipping the
  duplicate `&dev->phy` TX worker pass; `mt76` **108** patches, all strict
  `-F0`). Skipped `46be840fc6` (`sch_cake` `735` overflow-heap sift,
  `kmod-sched-cake` not built on either target), the `cake_mq` +
  `wireguard-tools` `txqueues` commits (`991c3b8a2c`, `ab53761ae7`,
  `baaa28ba1b`, `8cdc8da1e5`, `43322af5cd`), `622090d15b` (`advanced_setup`),
  and the self-reverted `34bc8a7e53` / `f2c6b91e9c` pair.
- **2026-12-12 sync & pesa1234 `next-r4.15.0` / `next-r4.20.0` check** — 524
  vanilla commits (`60c7bca644` → `8966964a68`), kernel **6.18.66 → 6.18.67**,
  upstream `mt76` → `2026-12-09` pending `d51a5f8f10cf` (+221 commits, aligned
  with vanilla), `hostapd` → `2026-12-03` (`96e58eab`, `PKG_RELEASE:=4`), and
  expanded `mac80211` `subsys/`. All fork commits replayed cleanly (diff-of-diffs
  exact at 40,425 payload lines across unchanged files); dropped upstreamed
  patches (`hostapd` `611` + `mtk/0043`, `mac80211` `mtk/0071`, and `mt76`
  `2016` key UAF, `9001`, `9999-26`, `9999-32`), renumbered `PR 26652`
  `928-ft-…` → `999-ft-…` (`21b085aade`, `PR 24038` `5df179eee9` unchanged),
  adapted `mt76` `1052` (`mvif->cntdwn`), `0009`/`1012`/`9510`/`9999-07`/`08`/`11`,
  and re-anchored `hostapd`/`mac80211`/`mt76` stacks at strict `-F0` with full
  compile and `ucode` bytecode + JSON schema verification. From pesa1234
  `next-r4.20.0.rss.sfo-mq.mtk` (`eba0deb05d`), ported all seven portable
  candidates: `cfb38cd512` (`999-9915` non-DSA GMAC queues `8–15`),
  `256c641d77` (`999-9926` RSS ring mode clear before `MTK_RING_PSE_MODE`,
  adapted to `soc->rx.desc_shift`), `8f4de09434` (`999-9927` per-ring RX DIM
  counters under `rx_dim_sample_lock`), `a51585fcd7` (`mt76` `9999-41` preserve
  EDCCA across channel changes), `7e840908a3` (`mac80211` `mtk/9999-06` AQL
  voice BA-session check), `11ad3f8986` (drop `mt76` `9903-mt76-ignore-dynamic-SMPS`),
  and `c5a6aba0af` (`wifi-scripts` `hostapd.uc` leave EDCCA thresholds and
  compensation to firmware/hostapd defaults unless configured in UCI); fork
  mediatek delta stands at **29** files, `mac80211/mtk` **24**, `hostapd/mtk`
  **26**, `mt76` **104**. Skipped the `sfo-mq` SQM/flowtable/IFB/cake series,
  `advanced_setup`, staged ZWDFS `999-005`/`999-006` refresh, and
  `wireguard-tools` `txqueues` drop.
- **2026-12-19 sync & pesa1234 `next-r5.0.0.rss.sfo-sqm.mtk` check** — 286
  vanilla commits (`8966964a68` → `e6c2d4b406`), kernel **6.18.67 → 6.18.68**
  (`a543300255`), and `mt76` → `2026-12-17` pending `8ff5a5a13ace` (aligned
  with vanilla). Rebased all 196 fork commits cleanly with exact
  diff-of-diffs; dropped upstreamed patches (`721-03` `mt7530` ATC/VTCR,
  `mt76` `9602` & `9999-05`), adapted kernel (`675-02`/`04`, `999-2711` onto
  upstream `736`), `mt76` (11 patches + `9999-08`), and `hostapd`
  (`mtk/999-avoid-clearing-vht-160-support-during-downgrading-bw` onto
  upstream `157`), keeping `PR 26652` (`999-ft-…`) as before and syncing
  `PR 24038` `675-04` (`65af4a6c58`). Removed obsolete
  `CONFIG_PACKAGE_kmod-mimic=y` from local `diffconfig.mt6000` and
  `diffconfig.openwrtone` after `mimic` `0.7.2` dropped its kmod for TC
  `act_csum` (`kmod-sched`, keeping CO-RE BTF `CONFIG_KERNEL_DEBUG_INFO_BTF=y`).
  Ported from pesa1234 `next-r5.0.0.rss.sfo-sqm.mtk` (`3353c0139a`;
  `dnsmasq` UDP `POLLERR` fix already merged in `vanilla/main`
  `113edb8ac5` as `036-…`):
  `ecbd831a6b` (`dnsmasq.init` reload exit status fix), `01f7ae9deb`
  (`hack-6.18/999-718` `sch_cake` split-GSO batch enqueue), `e9c8d67325`
  (drop `999-9902` + update `999-9909` + add `999-9933` enabling MT7981 RSS
  and gating `MTK_CDMP_STAG_EN` on DSA conduit presence), `9cd3b66ac7`
  (`mac80211` `mtk/9999-07` + `mt76` `9999-46` 2.4 GHz 256-QAM), `b8be490d8e`
  (`mt76` `9999-41` firmware EDCCA restore on stop), `e29873af0f`/`fe5f1cf45c`
  (`mt76` `9999-42` TX GI query), `641be03c4b` (`mt76` `9999-43` TX
  retry/failure counters), and `1a00df8ba2` (`mt76` `9999-22` + `9999-45`
  per-PHY iBF); fork mediatek delta stands at **29**, `mac80211/mtk` **25**,
  `hostapd/mtk` **26**, `mt76` **107** (plus `hack-6.18/999-718`). Skipped `39222ad47c`/`c634932e77` (EDCCA/radar
  log changes), `bridger` `NTF_USE` (`8aad81ef47`/`7710128218`), `9999-44`,
  `9999-48`, staged ZWDFS, and `advanced_setup`.
- **2026-12-26 sync & pesa1234 `next-r5.0.0.rss.sfo-sqm.mtk` check** — 232
  vanilla commits (`e6c2d4b406` → `b1a5dd519a`), kernel **6.18.68** unchanged
  (upstream backported `backport-6.18/707` flowtable teardown fix), `mt76`
  pin unchanged at `8ff5a5a13ace` (ahead of `openwrt/mt76` `master`),
  `hostapd` `PKG_RELEASE:=5` (`514ed9c98e`, PR 27656), and `firewall4` →
  `2026-12-23` (`59a9db83`, re-anchored `001-add-bridge-flowtable-support`
  context for `-F0` and `ucode -c` verified). Dropped `dnsmasq.init`
  reload-exit pick (superseded upstream by `49f25de7ea`, PR 27575) and the
  empty-delta `f2fs-tools` add+revert pair (`202` fork commits cleanly
  rebased); synced PR 26652 (`999-ft-…`) to `abf2d6e3fe` (dropped
  `src/ap/wpa_auth.h` comment hunk); PR 24038 (`65af4a6c58`) unchanged.
  Ported from pesa1234 `next-r5.0.0.rss.sfo-sqm.mtk` (`8c4a08e69f`, tag
  `pesa1234-r5.0.0-20261226`): `8c4a08e69f` (`mt76` `9510` keep
  `UNI_ALL_STA_TXRX_AIR_TIME`) and `dcc67214e1` (`mt76` `9999-50`
  `DIV_ROUND_CLOSEST` noise-floor rounding); skipped `9999-49` (MT7981 RX3
  noise-floor guard depends on skipped `9999-30` dedicated CAC), `mac80211`
  `mtk/9999-08` (background CAC timer-slack workaround; targets do not
  advertise `RADAR_BACKGROUND`), `646` `NTF_USE` PVID lookup
  (`9353072819`/`91905afb94`), and `firewall4` SQM refresh (`0c0b517825`);
  fork mediatek delta stands at **29**, `mac80211/mtk` **25**, `hostapd/mtk`
  **26**, `mt76` **108** (plus `hack-6.18/999-718`).
- **pesa1234 `next-r4.14.0.rss.mtk` check (2026-11-01, re-checked 2026-11-07)**
  — his branch sits on the same vanilla commit, kernel and mt76 pin as the
  2026-11-01 sync; his five new commits since r4.12.0 are the same
  re-anchoring work (hostapd on `ROBUST_AV`, mt76 on `0936617d`,
  `mtk_eth_soc` on 6.18.60, the WED drops) and were used as the reference
  where the payload is identical (`0007`, `0009`, `1051`, `999-9914`). His
  drop of `0000_001`–`0000_004` was taken on 2026-11-08 (see the mt76 row).
  One of his decisions is not taken: dropping `999-9910` outright (this fork
  keeps its cut-down `mtk_napi_del()`; his `2711` deletes the RSS NAPI
  contexts on the error path instead — same result). The
  2026-11-07 re-check found one new commit of his own, `5125522398`: the XDP
  statistics updates in `999-2711` take `hw_stats->stats_lock`, from
  mtk-openwrt-feeds `19c458b51` ("Fix XDP statistics corruption with RSS",
  RSS patch v5). Taken, verified against the feed commit (the other feed
  changes to `999-eth-09` since our port are 6.12-only restructurings).
  Everything else on his branch since is merged vanilla.
- **Not taken from pesa1234 `next-r4.9.2.rss.mtk`** — 32 of his fork-local
  commits are skipped. The range holds 945 non-merge commits total; the
  other 913 are verbatim vanilla OpenWrt. Reproduce the split with
  `git rev-list --no-merges --count
  pesa1234-r4.9.0-import-base..pesa1234-r4.9.2-import-base` → 945 (tags
  pinned at `next-r4.9.0.rss.mtk` tip `72ab39f45c` and
  `next-r4.9.2.rss.mtk` tip `611fea61ac`; vanilla merge-base
  `78f136f03d`). The tags exist because pesa1234's branch names move:
  `next-r4.9.0.rss.mtk` was force-updated *backwards* mid-port
  (`72ab39f45c` → `d23120ca5e`), and `next-r4.9.2.rss.mtk` is an
  ordinary remote-tracking ref that a routine `git fetch --prune`
  already deleted once during this fork's own review — so running the
  same command against the live branch names, or without `--no-merges`
  (16 merge commits, from pesa1234 merging `openwrt:main` rather than
  rebasing), will not reproduce 32/913. The backwards force-update
  would have added the commit that created his `9999-07`, already
  accounted for here via the `9999-03`/`9999-20` split above.

  The two danpawlik commits cited below are pinned by tag for the same
  reason, and it is no longer hypothetical: `683ef23b4d`
  (`danpawlik-firewall4-bridge-hardening`) and `16dd825f5e`
  (`danpawlik-ppe-wed-port`) were rebased out of his repository and are
  absent from **all 17** of his branches. When this was noticed on
  2026-09-04 they survived only as dangling objects in this clone, one
  `git gc` from being unrecoverable; both are now annotated tags pushed
  to origin. Adding a `danpawlik` remote does **not** substitute for
  this — the commits cannot be re-fetched from anywhere.

  These 32 are deliberately skipped:
  - `advanced_setup` (`96e05f752f`, `43a7ed27e2`, `8431be6fb6`, `fb585731e1`):
    a ~1065-line filogic init.d script that is mostly SMP-affinity/RPS/USB
    power control. Only its ATF portion is wanted; that is re-implemented as
    the ucode `vow_atf` option instead (see the runtime note below).
  - **ksmbd TCP keepalive** (`833a3e55ff`, `8c89b550ce`): skipped here because
    ksmbd is not used on these devices — but moot since 2026-09-01: pesa1234
    upstreamed them himself and vanilla OpenWrt now ships exactly these as
    `backport-6.18/503-01-v7.3-…` / `503-02-v7.3-…` (`065a9b9abc`), so the
    fork carries them as ordinary vanilla files.
  - **His `999-9922` WED WDMA TX hang patch** (`ec602512ab`): we carry
    upstream PR 24784's generic form
    (`generic/backport-6.18/734-...RESV_BUFF...`), which auto-drops on merge.
    Keeping both would collide.
  - **His `9999-07` `init_vif` unwind hunk**: upstream mt76 added the same
    unwind between his pin `59676919` and ours `2c84469c`; we inherit it via
    the `1012` re-anchor in `96c673c41e`. (The rest of his `9999-07` — three
    runtime-guard fixes — is taken separately as our fork-local `9999-20`.)
  - **`9999-17` fix-stranded-frames-in-tx-scheduler** (`bec97cd705`): already
    upstream in mt76 as a Felix Fietkau fix dated 2026-07-22, which our pin
    `2c84469c` (2026-08-18) already carries; applying it is a no-op
    ("Reversed (or previously applied) patch detected").
  - **His 6.12 backport twins**: both targets are `KERNEL_PATCHVER:=6.18`.
  - **ksmbd signing / session teardown** (`ba77feec2a`, `4b3d91053a`,
    `cccfb4cf28`, `331fb5fc7c`, `d05c645d9c`, `4b9eeef65b`, `aa9cb338e9`):
    these landed in vanilla OpenWrt as `backport-6.18/501-v7.1-...` and
    `502-v7.3-...`. `502-v7.3-...` is still carried as a vanilla file;
    `501-v7.1-...` was dropped by the 6.18.49 bump, having reached the stable
    kernel itself.

### Configuration flags (MTK extensions)

All of these have safe defaults — **none require configuration to boot**. With an
unmodified config, the generator behaves as follows:

| Flag | Default | Default behaviour (no user config) |
|---|---|---|
| EDCCA | `edcca_enable=1` | Auto-enabled (`edcca_enable=1`); `edcca_compensation` and `edcca_threshold` omitted unless configured (leaving firmware native thresholds `-65/-62/-59` on 2.4 GHz, `-69/-66/-63` on 5 GHz and hostapd `-6` compensation active) |
| `vendor_vht` | `0` (off) | No VHT/256-QAM on 2.4 GHz; standard 2.4 GHz operation (no `vendor_vht`/`ieee80211ac`/VHT caps emitted) |
| `itxbfen` (iBF) | unset | `ibf_enable` **not emitted** → driver/hostapd default implicit-BF behaviour (off unless set; `mt76` `9999-22` + `9999-45` track and apply iBF per PHY since 2026-12-19) |
| `etxbfen` (eBF) | `1` (on) | SU/MU beamformer + beamformee caps kept (explicit BF enabled); `etxbfen=0` drops them |
| `lpi_enable` | `0` | `lpi_enable=0` emitted → Low Power Indoor off |
| `sku_idx` | `0` | `sku_idx=0` emitted → default regulatory SKU / power table |
| `beacon_dup` | `1` | `beacon_dup=1` emitted → beacon duplication on |
| `obss_interval` | `300` | `obss_interval=300` emitted only when `ht_coex` is enabled; otherwise not emitted. User-overridable since 2026-09-06 (was hardcoded) |

Per-flag detail and config syntax follow.

**EDCCA** (Energy Detection CCA) — read by the ucode hostapd config generator from
`/etc/config/advanced`, applied per radio. Create an `edcca` section:

```
config edcca
	option edcca_enable    '1'    # 1=auto (default), 0=force-disable
	option compensation    '-6'   # dBm, range -126..126 (default -6)
	option thres_0         '-60'  # BW20  threshold (dBm)
	option thres_1         '-62'  # BW40  threshold
	option thres_2         '-59'  # BW80  threshold
	option thres_3         '-54'  # BW160 threshold (sent, but accepted and ignored by the driver since 2026-10-24: the firmware has BW20/40/80 thresholds only)
```

When the section is absent, `compensation`/`thres_0` are omitted, or `profile` is `'auto'`/`'default'`, only `edcca_enable=1` is emitted so MediaTek firmware keeps its native per-band thresholds and hostapd keeps its default compensation (`-6`). When explicit options are set under a non-`auto` profile, `edcca_enable` / `edcca_compensation` / `edcca_threshold` are emitted to the hostapd config (keys provided by the `mtk/` hostapd EDCCA patch) and preserved across channel switches via `mt76` `9999-41`.

**vendor_vht** — per-device option in `/etc/config/wireless` (`config wifi-device`),
boolean, to enable VHT (256-QAM) on 2.4 GHz:

```
config wifi-device 'radio0'
	option vendor_vht '1'
```

When set on a 2.4 GHz device, the ucode generator forces `ieee80211ac=1` and emits
the VHT capabilities (`vht_capab`, `vht_oper_chwidth`, `vht_oper_centr_freq_seg0_idx`)
for the 2.4 GHz radio in addition to `vendor_vht=1` — mirroring pesa's shell
`enable_ac || vendor_vht` logic. Normal 2.4 GHz operation (without `vendor_vht`) is
unaffected.

**iBF / eBF** — per-device options in `/etc/config/wireless` (`config wifi-device`):

```
config wifi-device 'radio0'
	option itxbfen '1'    # implicit TX beamforming -> hostapd ibf_enable=1 (omit option to leave unset)
	option etxbfen '1'    # explicit TX beamforming (default 1); set 0 to drop SU/MU beamformer+beamformee caps
```

`itxbfen` emits `ibf_enable=<0|1>` only when the option is present (`mt76` `9999-22` and `9999-45` track `ibf_phy_mask` and apply `sta_bfer_tlv`, debugfs, and vendor dump per PHY, so each radio honours its own `itxbfen` independently without overwriting the other band). `etxbfen=0`
clears `su_beamformer`/`su_beamformee`/`mu_beamformer` (VHT) and
`he_su_beamformer`/`he_mu_beamformer` (HE) before the capability strings are built.
The `ibf_enable` hostapd key is provided by the imported `mtk/` iBF hostapd patch.

**lpi_enable / sku_idx / beacon_dup** — per-device options in `/etc/config/wireless`
(`config wifi-device`), emitted on every radio with defaults (`lpi_enable=0`,
`sku_idx=0`, `beacon_dup=1`) and user-overridable:

```
config wifi-device 'radio0'
	option lpi_enable '0'   # Low Power Indoor mode
	option sku_idx    '0'   # regulatory SKU / power-table index
	option beacon_dup '1'   # beacon duplication
```

These hostapd keys are provided by the imported `mtk/` hostapd + mt76 patches.

`obss_interval` **is** a user option since 2026-09-06 (it was previously
hardcoded): the generator applies `set_default(config, 'obss_interval', 300)`
and emits it whenever `ht_coex` is enabled on the radio, so the default is
unchanged but a radio can override it. `mu_onoff` was added at the same time
(MU-MIMO control bitmap, 0-15); hostapd's `mtk/0014` already parsed the key
but nothing emitted it, so it was unreachable from UCI. It has no schema
default, so it is emitted only when set.

### Runtime: HW airtime fairness (`vow_atf`)

Upstream `openwrt/mt76` gained native **hardware airtime fairness (ATF)** — the
MAC's weighted-DWRR (VoW) scheduler balancing TX airtime between stations on the
offloaded/WED path where the host has no airtime accounting — in
[openwrt/mt76 `6b7b986`](https://github.com/openwrt/mt76/commit/6b7b98627bcc0b31423c52b730a8e3c8ed9a3349).
This fork tracks upstream mt76, so it is present on the **GL-MT6000** (mt7986) and
**OpenWrt One** (mt7981); mt7915 is excluded.

It is **enabled by default** and toggled at runtime via debugfs (device-wide; ATF
and WATF together):

```
cat  /sys/kernel/debug/ieee80211/phy0/mt76/vow_atf     # 1 = on, 0 = off
echo 0 > /sys/kernel/debug/ieee80211/phy0/mt76/vow_atf # disable
echo 1 > /sys/kernel/debug/ieee80211/phy0/mt76/vow_atf # enable
```

The phy number can vary — find it with
`ls -d /sys/kernel/debug/ieee80211/phy*/mt76/vow_atf` — and a raw debugfs write like
the above is **not** persistent across reboot or Wi-Fi restart. The fork also adds a
sibling `…/mt76/vow` file (patch `9999-07`) for finer VoW tuning (WATF per-level
quantum, per-station DRR quantum, deficit bound, dumps); `vow_atf` is the plain
on/off switch.

Since 2026-08-30 the switch is also settable declaratively, per radio, in
`/etc/config/wireless`:

```
config wifi-device 'radio0'
	option vow_atf '1'   # 1 = on, 0 = off; unset leaves the driver default alone
```

`files-ucode/lib/netifd/wireless/mac80211.sh`'s `setup_phy()` writes this option to
the debugfs file above on every radio bring-up (boot or `wifi reload`), so — unlike
a raw debugfs poke — it survives a restart. Leaving the option unset writes nothing,
matching how every other optional flag in this fork's ucode pipeline behaves.
**Because the underlying knob is device-wide** (it sets `dev->vow_atf_en`, a
`mt7915_dev` field, not a per-phy one) **despite being exposed per-radio in both
the schema and this config syntax**, setting `radio0` and `radio1` to conflicting
values does not average or error — it silently resolves to whichever radio's
`setup_phy()` ran last. Use the same value on every radio of a multi-radio device.
This replaces the ATF handling in pesa1234's `advanced_setup` init.d script
(`advanced.@defaults[0].atf_enable`, commits `96e05f752f`/`43a7ed27e2`/`8431be6fb6`/
`fb585731e1`), which this fork does not carry — that script is ~1065 lines, mostly
SMP-affinity/RPS/USB power control unrelated to WiFi; only its ATF portion was
wanted, and it is now this ucode option instead.

## Download

Built firmware images are available for many architectures and come with a
package selection to be used as WiFi home router. To quickly find a factory
image usable to migrate from a vendor stock firmware to OpenWrt, try the
*Firmware Selector*.

* [OpenWrt Firmware Selector](https://firmware-selector.openwrt.org/)

If your device is supported, please follow the **Info** link to see install
instructions or consult the support resources listed below.

##

An advanced user may require additional or specific package. (Toolchain, SDK, ...) For everything else than simple firmware download, try the wiki download page:

* [OpenWrt Wiki Download](https://openwrt.org/downloads)

## Development

To build your own firmware you need a GNU/Linux, BSD or macOS system (case
sensitive filesystem required). Cygwin is unsupported because of the lack of a
case sensitive file system.

### Requirements

You need the following tools to compile OpenWrt, the package names vary between
distributions. A complete list with distribution specific packages is found in
the [Build System Setup](https://openwrt.org/docs/guide-developer/build-system/install-buildsystem)
documentation.

```
binutils bzip2 diff find flex gawk gcc-6+ getopt grep install libc-dev libz-dev
make4.1+ perl python3.8+ rsync subversion unzip which
```

### Quickstart

1. Run `./scripts/feeds update -a` to obtain all the latest package definitions
   defined in feeds.conf / feeds.conf.default

2. Run `./scripts/feeds install -a` to install symlinks for all obtained
   packages into package/feeds/

3. Run `make menuconfig` to select your preferred configuration for the
   toolchain, target system & firmware packages.

4. Run `make` to build your firmware. This will download all sources, build the
   cross-compile toolchain and then cross-compile the GNU/Linux kernel & all chosen
   applications for your target system.

### Related Repositories

The main repository uses multiple sub-repositories to manage packages of
different categories. All packages are installed via the OpenWrt package
manager called `opkg`. If you're looking to develop the web interface or port
packages to OpenWrt, please find the fitting repository below.

* [LuCI Web Interface](https://github.com/openwrt/luci): Modern and modular
  interface to control the device via a web browser.

* [OpenWrt Packages](https://github.com/openwrt/packages): Community repository
  of ported packages.

* [OpenWrt Routing](https://github.com/openwrt/routing): Packages specifically
  focused on (mesh) routing.

* [OpenWrt Video](https://github.com/openwrt/video): Packages specifically
  focused on display servers and clients (Xorg and Wayland).

## Support Information

For a list of supported devices see the [OpenWrt Hardware Database](https://openwrt.org/supported_devices)

### Documentation

* [Quick Start Guide](https://openwrt.org/docs/guide-quick-start/start)
* [User Guide](https://openwrt.org/docs/guide-user/start)
* [Developer Documentation](https://openwrt.org/docs/guide-developer/start)
* [Technical Reference](https://openwrt.org/docs/techref/start)

### Support Community

* [Forum](https://forum.openwrt.org): For usage, projects, discussions and hardware advise.
* [Support Chat](https://webchat.oftc.net/#openwrt): Channel `#openwrt` on **oftc.net**.

### Developer Community

* [Bug Reports](https://bugs.openwrt.org): Report bugs in OpenWrt
* [Dev Mailing List](https://lists.openwrt.org/mailman/listinfo/openwrt-devel): Send patches
* [Dev Chat](https://webchat.oftc.net/#openwrt-devel): Channel `#openwrt-devel` on **oftc.net**.

## License

OpenWrt is licensed under GPL-2.0
