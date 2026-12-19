> **MERGED — Dec 18, 2026.** Robert approved the btk + blib merge; this repo's `libs/` reference set now lives in [bobtk](https://github.com/robertpelloni/bobtk) under `libs/` at the same pins. This repository is retained, archived, as reference history. Nothing here was deleted.

# blib

**b[lib] — the companion absorption library.**

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No code merging has been done.

Where [btk](https://github.com/robertpelloni/btk) unifies Robert's own toolkit
line (bcs / bqt / bgtk), blib gives the **other major UI libraries** the same
treatment Robert gave his own: improve, mix, and rename them into the family,
and port them to the major languages (C, C++, Rust, Go, C#, Java, TypeScript,
Python). The two lines merge as **bobui/bui/btk** once both stagings are
reported. Build instructions live in [BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules

`family/` — the same family libs as btk (identical pins):

| Path | Source | Pin |
|---|---|---|
| family/bcs | robertpelloni/bcs | fd8d7d008474b451de85abdde87e069c3427d8cf |
| family/bqt | robertpelloni/bqt | d0ddf3517913daca8836841614fa70e1b4cdddd4 |
| family/bgtk | robertpelloni/bgtk | fbb446c9bbe8e200b703b6437d5bc20a064d1392 |

`libs/` — the other major UI libraries (upstream pins verified live 2026-12-18):

| Path | Source | Pin |
|---|---|---|
| libs/qtbase | qt/qtbase | f19525218d41f1424aacb4d4f9c59bc1db607c75 |
| libs/qtdeclarative | qt/qtdeclarative | 3e4da74f55ce5f087b0777a0b6bd9d93d2b06149 |
| libs/gtk | GNOME/gtk | d16ea3818d40a6ef21b85dad5b6b95abf65a9a71 |
| libs/kwidgetsaddons | KDE/kwidgetsaddons | 7660c5398fdbeda4c579b8f26c59c1fe7fd6c389 |
| libs/kxmlgui | KDE/kxmlgui | f2e8b983fe05936ec2e5223adce265ea1425ac23 |
| libs/juce | juce-framework/JUCE | 70ab2dbca5af5768dea1c1c2de71cff9f74e7c85 |
| libs/ultimatepp | ultimatepp/ultimatepp | 2d9955dc8da12176449f632b374eaab828a188c4 |
| libs/wxwidgets | wxWidgets/wxWidgets | 083d5055dde8f8c098bfe93e07b961534952bf4b |
| libs/imgui | ocornut/imgui | 8dde375683cea5269785c31aa8f9e506f4ecce1d |
| libs/flutter | flutter/flutter | fc7c2e12af384d27476d287f759a86977e1ba067 |
| libs/avalonia | AvaloniaUI/Avalonia | 42413f0d2651663679d924f5c0a9601c214bd08f |
| libs/javafx | openjdk/jfx | 31f6bcf2f39562b7cdfc7fafa6162765e7709691 |
| libs/winui | microsoft/microsoft-ui-xaml | a4cb74542853a3976e6c54aef54a4a88d6f9a486 |
| libs/slint | slint-ui/slint | 9d7cec40478e0105a50926ab32c0ce07a4faed9a |
| libs/lvgl | lvgl/lvgl | a927455a7075e529f1d398224edad0598b365e07 |
| libs/electron | electron/electron | a433d84d42cfcd59ecef72e49db6e0937341b742 |
| libs/tauri | tauri-apps/tauri | acbafd457c499f61f1dab258b9c25838f2389164 |
| libs/raylib | raysan5/raylib | 2b48faf0e3e8aeea97e0e4c5df8b47b586baf49f |
| libs/gwen | matt-attack/GWEN | cda4170e30d7d3640270373a7632ae97a15a66b3 |

Registry: `~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §5.4.
