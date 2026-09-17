# Third-party attribution

## Pixabay Content License (license verification)

- Governing terms: Pixabay Content License
  (https://pixabay.com/service/license-summary/, verified 2026-07-25
  via the live page)
- Finding: PERMITTED. Content is free to use, free for commercial
  use, may be modified, and requires no attribution. Prohibited uses
  relevant here: selling or distributing Content "on a Standalone
  basis" ("where no creative effort has been applied to the Content
  and it remains in substantially the same form"). The sounds below
  ship processed (downmix, resample, trim, renormalize) and embedded
  as event-wired SFX inside this authored mod - incorporation into a
  larger work, not standalone distribution.
- NOTE: this license is neither CC0 nor CC-BY. The UI-SFX brief's
  "CC0/CC-BY only" constraint was amended by the mod author on
  2026-07-25 by supplying these files for inclusion.
- House rule: attribution ships anyway, per entry, below.

## Pixabay: Elemental Magic Spell Impact Outgoing (SP gain)

- Creator: RescopicSound (https://www.rescopicsound.com)
- Original title: Elemental Magic Spell Impact Outgoing
- Source:
  https://pixabay.com/sound-effects/elemental-magic-spell-impact-outgoing-228342/
- License: Pixabay Content License (see verification above)
- Accessed: 2026-07-25, downloaded by the mod author
- Source MP3 SHA-256 (not distributed; 48 kHz stereo, 3.19 s):
  `02AB5C0879FE6ED60EE4B458BC500341EF1E385CD311BD86C00DE165B94C1DC6`
- Adaptation (`tools/prep_recorded_sfx.py`): downmixed to mono,
  DC-removed, trimmed to 2.4 s (tail below -43 dBFS RMS cut),
  peak-normalized to -6 dBFS, 0.35 s fade-out.
- Shipped file: `sp_gain.wav` SHA-256
  `1576A783F9BD32DCDEBD9F71D234F4292A9B4BB6DED33806B42F6BFAF01B2CB6`

## Pixabay: Elemental Magic Spell Impact Incoming (SP use)

- Creator: RescopicSound (https://www.rescopicsound.com)
- Original title: Elemental Magic Spell Impact Incoming
- Source:
  https://pixabay.com/sound-effects/elemental-magic-spell-impact-incoming-228343/
- License: Pixabay Content License (see verification above)
- Accessed: 2026-07-25, downloaded by the mod author
- Source MP3 SHA-256 (not distributed; 48 kHz stereo, 3.31 s):
  `68201207DB43F4E661AFCFC727C75CC175397DCC2AC37796AEB6396DF70A5B81`
- Adaptation (`tools/prep_recorded_sfx.py`): downmixed to mono,
  DC-removed, trimmed to 2.6 s, peak-normalized to -3 dBFS, 0.35 s
  fade-out. Ships as the SP-activate cue, replacing the synthesized
  zap.
- Shipped file: `sp_activate.wav` SHA-256
  `E62D697DE247E2D0AF284DD5E0314CAA50D3B9E93653D6ECCC0894F64209C75B`

## Freesound: Guitar Death (song-fail sting)

- Creator: dreggsome
- Original title: Guitar Death
- Source: https://freesound.org/people/dreggsome/sounds/795415/
- License: Creative Commons 0 (CC0 1.0)
- License link: https://creativecommons.org/publicdomain/zero/1.0/
- Accessed: 2026-07-25, downloaded by the mod author
- Source WAV SHA-256 (not distributed; 44.1 kHz 24-bit stereo, 9.0 s):
  `208CEF4559DC89B90ADAAE95E5C414B2E498BF0227798BA1470C4EEA46257F0A`
- Adaptation (`tools/prep_recorded_sfx.py`): downmixed to mono,
  resampled to 48 kHz, DC-removed, trimmed to 6.0 s (the source's last
  3 s are amp decay below -30 dBFS RMS), peak-normalized to -3 dBFS,
  0.5 s fade-out.
- Shipped file: `song_fail_electric.wav` SHA-256
  `7E04FFDD080F9CFF4FB97599D1BC3699549BBDCF6B20983E033F026C2AF0B93E`

CC0 requires no attribution; it is provided anyway, per this project's
house rule that attribution ships with every distribution.

## Freesound: Guitar Hero Miss 1-5 (electric miss one-shots)

- Creator: dreggsome
- Original titles: Guitar Hero Miss 1 .. Guitar Hero Miss 5 (pack
  "Guitar Hero style 'miss' sound effects")
- Sources: https://freesound.org/people/dreggsome/sounds/845698/
  through .../845702/ (sequential ids 845698-845702)
- License: Creative Commons 0 (CC0 1.0) on all five
- License link: https://creativecommons.org/publicdomain/zero/1.0/
- Accessed: 2026-07-25, downloaded by the mod author
- Provenance note: these are ORIGINAL recordings, not game audio. Per
  the uploader on every page: "Recorded using my Jackson Kelly into
  NeuralAmpModeler with a JCM800 sim." A style-alike of a miss sound
  is not protectable; the recordings are the uploader's own, so spec
  12 is satisfied.
- Source WAVs (44.1 kHz 24-bit stereo, not distributed), SHA-256:
  - 845698: `15522C014D5AC5E80EFA07E213902E57BC791E047E018C86FECF85E784CEB72D`
  - 845699: `9742266B4238B08F2DE4A60E80C42661AAF722EEC8DD291CB351F7E2F8B791C3`
  - 845700: `DFB2416FBCFFB006004ED9E484CC9210D1E9298D71A71315DCBD3507F3DAC63D`
  - 845701: `AEC21207EBFDA1E4AF5840D0E3055B214596275810E01836CAC06FE771CE5EF7`
  - 845702: `9A57E348E81CDF2E0FB8C7D94D916E8EA7BEA8BB595E11EA2EC3A24CDC573C66`
- Adaptation (`tools/prep_recorded_sfx.py`): downmixed to mono,
  resampled to 48 kHz, DC-removed, peak-normalized to -6 dBFS (the
  level convention of the synthesized miss1..3 they replace in the
  electric context), 20 ms fade-out.
- Shipped files `miss_electric1..5.wav`, SHA-256:
  - 1: `A615121823FB607C7DF7F86A630B3AE0DB02D50A46A409C2C173869FFEE8E2F5`
  - 2: `FB29CD8DAED74AF87CAA320659CB22B9F6D5975DE305F7EB13A885FF0444AD4F`
  - 3: `0837C6AE0E4089E284029583EEA8F5C95088F57A9DC26FEAC131A7C8C15A0B53`
  - 4: `949A2FDAA500386C586E62554108041B531EDCCE58F6B2FDEB8B6EB25B77DD11`
  - 5: `8C27E5D9AE5D5DD32614DD43A3E7153CB57A9B7BD00C426348BB482B97CC849B`

CC0 requires no attribution; it is provided anyway, per this project's
house rule that attribution ships with every distribution.

## Freesound: Victory (Rock Guitar Tapping) (song-pass sting)

- Creator: DeathToMayo
- Original title: Victory (Rock Guitar Tapping)
- Source: https://freesound.org/people/deathtomayo/sounds/244022/
- License: Creative Commons 0 (CC0 1.0)
- License link: https://creativecommons.org/publicdomain/zero/1.0/
- Accessed: 2026-07-25, downloaded by the mod author
- Source WAV SHA-256 (not distributed; 44.1 kHz 32-bit float stereo,
  1.5 s):
  `260228EF6165E1B3B560624D0DD9FA7B8B3B78648CCFA9E2934FE4D536A5CFF2`
- Adaptation (`tools/prep_recorded_sfx.py`): downmixed to mono,
  resampled to 48 kHz, DC-removed, peak-normalized to -3 dBFS, 50 ms
  fade-out; full 1.5 s length kept.
- Shipped file: `song_pass_electric.wav` SHA-256
  `2EC7A8E177E44CB304B4CA5F68F04BB1BB8CEC5F734BA18F39BE2C8251CA08E8`

CC0 requires no attribution; it is provided anyway, per this project's
house rule that attribution ships with every distribution.

## Adobe Mixamo animation library (license verification)

- Source: https://www.mixamo.com
- Governing terms: Adobe General Terms of Use, Section 3.6 "Content Files"
  (https://www.adobe.com/legal/terms.html, published October 3, 2025);
  Mixamo has no Product Specific Terms, so the default Content Files
  license applies. Official FAQ:
  https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html
- Verified: 2026-07-25
- Finding: PERMITTED WITH CONDITIONS. Section 3.6 grants a royalty-free
  license to modify Content Files and to "reproduce and distribute Content
  Files only in connection with your End Use", while prohibiting
  distribution "on a stand-alone basis, outside of the End Use". The FAQ
  explicitly lists "Create video games" as a permitted project type.
  Community precedent: multiple long-lived Nexus mods openly ship
  Mixamo-derived Skyrim animations (Nexus SSE 66996, 124024, 132871) with
  no known takedowns.
- Conditions observed by this project:
  1. Only converted .hkx files retargeted to Skyrim's skeleton are
     distributed. The downloaded FBX source files stay out of every
     archive, like the Sketchfab sources below.
  2. The animations ship embedded in this authored mod (custom Open
     Animation Replacer conditions, retiming, and edits), never as a raw
     animation pack.
  3. The Adobe license is non-sublicensable: Mixamo-derived files in this
     mod remain under Adobe's terms and are excluded from any open re-use
     permissions granted on the mod's own content.
- Attribution is not required by Adobe. It is provided anyway, per clip,
  below, following this project's house rule that attribution ships with
  every distribution.

Per-clip entries are added to this file as clips are converted, with the
clip's Mixamo catalog name, download settings, access date, and the SHA-256
of both the downloaded FBX and the shipped hkx.

## Mixamo clip: Singing

- Source: https://www.mixamo.com (catalog clip name "Singing")
- Accessed: 2026-07-25, downloaded by the mod author with their Adobe
  account (FBX Binary, 60 FPS, Without Skin, Keyframe Reduction none)
- Source FBX SHA-256 (not distributed):
  `30B3D4D45FF2BB5524387933DCE9797514F3BF6AACB2825C88840DBF29308E67`
- Adaptation: retargeted to Skyrim SE's vanilla human skeleton, hip
  translation limited to vertical so the performer holds the stage mark,
  resampled to 30 fps, converted to hk_2010 64-bit hkx.
- Currently NOT shipped: the singer slots all use the Rapping clip below
  for now. The downloaded source is retained for future use under the same
  terms.
- License: Adobe General Terms of Use, Section 3.6 Content Files (see the
  verification section above). Non-sublicensable; excluded from any open
  re-use permissions on this mod.

## Mixamo clip: Rapping

- Source: https://www.mixamo.com (catalog clip name "Rapping")
- Accessed: 2026-07-25, downloaded by the mod author with their Adobe
  account (FBX Binary, 60 FPS, Without Skin, Keyframe Reduction none)
- Source FBX SHA-256 (not distributed):
  `C22511A7B745438DBDC4E8747C6805599889AAD4B5A0994B8093B6E5B5E1188C`
- Adaptation: retargeted to Skyrim SE's vanilla human skeleton, mirrored
  left-right so the gesturing hand matches the hand holding the spectral
  microphone, hip translation limited to vertical, resampled to 30 fps,
  converted to hk_2010 64-bit hkx. Used for all three singer slots.
- Shipped files (byte-identical content in three vanilla filenames:
  `idledrinkpotion.hkx`, `special_cicerodance1.hkx`,
  `special_cicerodance2.hkx`), SHA-256 each:
  `8C8C1522C76870E4A9651B2A8DA1D37AAB68CD81269C8E89D15ABAFC157784B8`
- License: Adobe General Terms of Use, Section 3.6 Content Files (see the
  verification section above). Non-sublicensable; excluded from any open
  re-use permissions on this mod.

## Mixamo clip: Guitar Playing

- Source: https://www.mixamo.com (catalog clip name "Guitar Playing")
- Accessed: 2026-07-25, downloaded by the mod author with their Adobe
  account (FBX Binary, 60 FPS, Without Skin, Keyframe Reduction none;
  Mixamo's clip parameters such as Style/Guitar Position/Stance/Overdrive
  are baked into the export at download time)
- Source FBX SHA-256 (not distributed):
  `548D953E834FCFB42D95D625CA9361CEF01E8CB0711412BDFE365FE278945549`
- Adaptation: retargeted to Skyrim SE's vanilla human skeleton, hip
  translation limited to vertical, loop seam blended, resampled to 30 fps,
  converted to hk_2010 64-bit hkx. Replaces the rhythm guitarist's lute
  loop.
- Shipped file: `animobjectluteloop.hkx` (Rhythm Guitarist submod, and the
  same file again in the Player Guitar submod for the player's electric
  performances) SHA-256
  `249BBD16564D7E7BDEBD4A681419C96FC06F75BAF9FA30BB2D6243A56B097C27`
- License: Adobe General Terms of Use, Section 3.6 Content Files (see the
  verification section above). Non-sublicensable; excluded from any open
  re-use permissions on this mod.

## Mixamo clip: Bass Playing

- Source: https://www.mixamo.com (catalog clip name "Bass Playing")
- Accessed: 2026-07-25, downloaded by the mod author with their Adobe
  account (FBX Binary, 60 FPS, Without Skin, Keyframe Reduction none;
  Mixamo clip parameters baked at download time)
- Source FBX SHA-256 (not distributed):
  `3DF7A8B505162E7BB98EDCAE1D5B2B8E1483445F2A22CB5811A71C980C03CAA4`
- Adaptation: retargeted to Skyrim SE's vanilla human skeleton, hip
  translation limited to vertical, loop seam blended, resampled to 30 fps,
  converted to hk_2010 64-bit hkx. Replaces the bassist's lute loop.
- Shipped file: `animobjectluteloop.hkx` (Bassist submod) SHA-256
  `16C41710E60248D0828F799AB6CA6B2667F075C591F5EEA6D0482DF14F1E7DFC`
- License: Adobe General Terms of Use, Section 3.6 Content Files (see the
  verification section above). Non-sublicensable; excluded from any open
  re-use permissions on this mod.

## Gibson SG Guitar

- Creator: Ryan_Nein
- Original title: Gibson SG Guitar
- Source:
  https://sketchfab.com/3d-models/gibson-sg-guitar-2007af7561fe46958d1f7e92dff8a40d
- Published: 2022-04-18
- License: Creative Commons Attribution (CC BY)
- License link: https://creativecommons.org/licenses/by/4.0/
- Accessed: 2026-07-24
- Sketchfab model UID: `2007af7561fe46958d1f7e92dff8a40d`
- Source GLB SHA-256:
  `13F09B481C03E381DE0804C6F15EF67A46CFCC4311B58BF6105930F1B90957E0`

The exact Sketchfab UID was obtained from an Objaverse mirror after the
official Sketchfab page required an interactive account connection. Objaverse
metadata identified the same creator, source URL, UID, and CC BY license. The
official Sketchfab page remains the canonical attribution link.

The BardHero Electric adaptation converts the creator-provided GLB and
textures for Skyrim Special Edition. It joins the source mesh parts, creates a
Skyrim lighting material, converts the OpenGL normal map to DirectX, derives a
specular mask from the source metallic channel, and adjusts scale, origin, and
orientation for use as an inventory item and performance prop.

No claim is made to the original model or texture artwork. Attribution must
remain with every distribution of the converted asset.

## Adventure Time Marceline's Base

- Creator: Tomasz Klebek (`TomaszKlebek`)
- Original title: Adventure Time Marceline's Base
- Source:
  https://sketchfab.com/3d-models/adventure-time-marcelines-base-8baa8c0ee42340779caf376fc753d331
- License: Creative Commons Attribution 4.0
- License link: https://creativecommons.org/licenses/by/4.0/
- Accessed: 2026-07-25
- Sketchfab model UID: `8baa8c0ee42340779caf376fc753d331`
- Original download archive SHA-256:
  `379C0E4B23F3C8A3B239F8997A3F880A3C46AF6CAD2E498EE64853D45EC9A809`
- Source FBX SHA-256:
  `0F68D8A7949B03CC06DBC0612EF113B2648D53043AB81F15CC952156462B309F`

This model is recognizably derived from Marceline's bass in Adventure Time.
It is intentionally confined to the non-lore-friendly BardHero Electric
addon. The BardHero Electric adaptation converts the FBX and textures for
Skyrim Special Edition, derives a DirectX normal/specular texture, and aligns
the model to Skyrim's native two-handed weapon skeleton.

No claim is made to Adventure Time, Marceline, or the original model and
texture artwork. Attribution must remain with every redistribution of the
converted asset.

## Guitar

- Creator: Anastasiya Vdovenko (`Anastasiya_Vdovenko`, `space_mango`)
- Original title: Guitar
- Source:
  https://sketchfab.com/3d-models/guitar-0959dfc2089b4bb29dda2b26cf92ef98
- License: Creative Commons Attribution 4.0
- License link: https://creativecommons.org/licenses/by/4.0/
- Accessed: 2026-07-25
- Sketchfab model UID: `0959dfc2089b4bb29dda2b26cf92ef98`
- Source GLB SHA-256:
  `EEE1CEB7F2B710EA94B825312314E753BF0ADDD01BB9C586341FB2535985E456`

The BardHero Electric adaptation converts the creator-provided GLB and packed
texture for Skyrim Special Edition, creates a DirectX normal/specular texture,
and aligns the model to Skyrim's lute animation-object attachment. It is used
as the summoned rhythm guitarist's visually distinct instrument.

No claim is made to the original model or texture artwork. Attribution must
remain with every redistribution of the converted asset.

## Original synthesized audio (no third-party rights)

Eleven UI sounds ship; the nine entries above cover the recorded ones. The
remaining two are BardHero's own work and carry no attribution obligation.
They are recorded here so the counts reconcile, because an unexplained gap
between what ships and what is attributed invites exactly the question this
document exists to answer.

- `banner_pop.wav` (streak banner)
- `score_tick.wav` (results tally loop)

Both are rendered by `tools/gen_ui_sfx.py`, which synthesizes the entire UI
set from noise, sine and Karplus-Strong plucked strings with no sampled audio
of any kind, on the same rule that governs the art: nothing sourced from
Guitar Hero or Clone Hero goes anywhere near it. `banner_pop` is band-limited
noise shaped into a whoosh over a synthesized drum hit. `score_tick` is a
seamless 1.2 s loop of twenty ticks on an exact 60 ms grid, its loop edges and
tick pitch checked by `tools/verify_ui_sfx.py`.

The generator also renders cues that are not currently wired (`move`,
`confirm`, `back`, `milestone`, `sp_ready`, `sp_spend_end`, `song_clear`,
`song_clear_flawless`). Those do not ship. Its synthesized `sp_activate` was
superseded by the Pixabay recording documented above.
