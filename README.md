# Hammurabi

**Live captions and translation for anything your computer plays or hears. Fully local.**

[![The Hammurabi caption overlay over a video](https://hammurabi.menzo.dev/img/overlay.webp)](https://hammurabi.menzo.dev)

- 💬 Caption system audio, your microphone, or both
- 🌍 Translate into 26 languages
- 🔊 Hear captions read aloud in a natural voice
- 🔒 Audio stays on your computer. Free, with no account or API key

## 📦 Download

| Your computer | File |
|---|---|
| Windows 10/11 | [`hammurabi-windows-x64-setup.exe`](https://github.com/canmenzo/hammurabi/releases/latest/download/hammurabi-windows-x64-setup.exe) |
| Windows + NVIDIA RTX 50 series | [`hammurabi-windows-cuda-setup.exe`](https://github.com/canmenzo/hammurabi/releases/latest/download/hammurabi-windows-cuda-setup.exe) |
| Windows + any GPU, reads in the speaker's voice | [`hammurabi-windows-gpu-setup.exe`](https://github.com/canmenzo/hammurabi/releases/latest/download/hammurabi-windows-gpu-setup.exe) |
| macOS, Apple silicon | [`hammurabi-macos-arm64.zip`](https://github.com/canmenzo/hammurabi/releases/latest/download/hammurabi-macos-arm64.zip) |
| Linux x64 | [`hammurabi-linux-x64.tar.gz`](https://github.com/canmenzo/hammurabi/releases/latest/download/hammurabi-linux-x64.tar.gz) |

Listening runs on a graphics card only in the RTX 50 download and on Macs; elsewhere it runs on the processor, where the Tiny and Base speech models keep up best. Subtitles on screen and the Natural translator work with any graphics card. Settings marks the speech and translation models that suit your graphics card, and a copy of the regular Windows build installed on an RTX 50 series card offers to switch itself to the RTX 50 build.

The builds are not code signed yet:

- **Windows:** run the installer. It installs for your user, no administrator rights needed, and Hammurabi updates itself from then on, while captions are off. On "Windows protected your PC", click **More info > Run anyway**.
- **macOS:** move `Hammurabi.app` to Applications, run `xattr -dr com.apple.quarantine /Applications/Hammurabi.app`, and allow **System Audio Recording** when asked.
- **Linux:** run `tar -xzf hammurabi-linux-x64.tar.gz && ./hammurabi-linux-x64/hammurabi`. Use X11, and PulseAudio or `pipewire-pulse` for system audio.

## ▶️ Use

Press `Alt+Shift+T` to start or stop captions, and drag a caption to move them. Right-click the tray icon for everything else.

The app speaks English, Turkish, Spanish, Portuguese and Chinese, in your system's language when it is one of them. Change it in Settings > General, where its windows can also be set to dark or light instead of following the system.

The first start downloads a speech model (up to about 1.6 GB). Translation downloads another 1.7 GB, or 5 to 7 GB for the Natural translator.

## 🎥 Streaming

To put captions on a stream, turn on **Settings > Captions > Captions as a web page** and add `http://127.0.0.1:7460` to OBS as a Browser source. Add `?scale=1.5` to the address to make them larger, and `&bottom=15` to lift them above a game's own subtitles.

For games and films, pick the **Natural** translator in Settings > Translate (Windows, needs a graphics card): it reads slang and tone where the fast one translates word for word.

Where every word counts and the graphics card has room, pick the **Large** speech model in Settings > Listen: it hears fast, slangy talk noticeably better, about a tenth of a second later. Beside a stream to three sites it kept up in our tests; with four more encodes on the card its captions came about a second behind, and should it fall much further than that, Hammurabi goes back to Turbo by itself.

For a console on a capture card, set **Settings > Listen** to Microphone and pick the card, so that Hammurabi hears the game itself and not what the PC plays.

A game that shows subtitles of its own, in a language you want translated, can be read instead of listened to (Windows): turn the game's subtitles on, pick **Subtitles on screen** in Settings > Listen, and choose the game's window, or for a console OBS's projector of the capture card (right-click the source > Windowed Projector; it may sit behind other windows but not be minimized, and is read best at 1920 wide or more). Slang and names come out as the game wrote them, fewer words are wrong than when listening, and a line is translated as it appears, often before it has been spoken. Captions that grow word by word from the left, as a video site's automatic ones do, are read too, a row at a time. Otherwise it reads subtitles at the bottom middle of the picture: white ones over any scene but a white wall or sky, and thin, off-white or coloured ones where the game sets them on a dark ground. Light grey English subtitles with a black outline, as in Red Dead Redemption, are read over bright ground as well. If the game can put a dark background behind its subtitles, turn that on. Settings shows a small live picture of what is read, with the subtitle area lit: drag its top and bottom around the subtitles, and its sides to the sides of the video when that does not fill the window, as in a web page.

With **Cover the game's subtitles** (on by default, in Settings > Captions) the translation follows the game's own subtitle in a box as wide and tall as the subtitle or the translation, whichever is larger. By default the box is see-through and stands just under the subtitle, so both are read; made opaque and moved back up, it stands right over the subtitle and hides it, and only the translation shows. Under Settings > Captions the translation in it takes the size, colour and edge set for translated text, and the box takes the background colour set for captions with an opacity of its own, set on the same Background row while the game's subtitles are covered (0% by default; below 100% the game's subtitle shows through). The box can be moved right or left and up or down from the subtitle by up to 30% of the picture (6% down by default), given more or less room around the subtitle, and kept narrower than 50% of the picture, which is the widest it grows by default. The settings a cover does not use are greyed out there. The box comes up as soon as the subtitle does, empty until the translation is in, follows it, and goes once the subtitle is gone and the translation has been up for the usual time. The captions web page covers it the same way for a stream: it places the box as a part of the page, so the Browser source has to lie over the whole game picture, as a full-canvas source does. Turn it off to have the translation in the caption box instead.

Captions share the graphics card with the stream's encoders. A stream to three sites from OBS (its own NVENC encode at the slowest preset with two passes, and two more from a multistream plugin with look-ahead and adaptive quantization on) cost them nothing in our tests, and four more plain encodes on top of that a tenth of a second. Six extra encodes that all had look-ahead and adaptive quantization on, which run on the card's compute engine like the speech model, made captions two to four times later and cost the stream frames.

Captions follow speech by a bit over half a second. A stream can hide that: delay the game in OBS by as much (a Render Delay filter on its video, Sync Offset under Advanced Audio Properties for its sound), and viewers get each caption as the line is said. Start Hammurabi before going live, since loading its models is the one moment it can cost a stream a few frames.

## 📄 License

Copyright (c) 2026 menzo. [GPL-3.0](LICENSE): you may use, change and share it, and if you distribute a changed version you have to share its source under the same license.

Additional permission under GNU GPL version 3 section 7: you may link or combine Hammurabi with NVIDIA's CUDA libraries, or modified versions of them, and distribute the result.

Some downloads have their own licenses:

- [Gemma 4](https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf) (Natural translator): Apache-2.0
- [Supertonic 3](https://huggingface.co/supertone-oss-archive/supertonic-3): OpenRAIL-M
- [OmniVoice](https://huggingface.co/k2-fsa/OmniVoice) (speaker's voice): personal, non-commercial use only

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the rest.
