<p align="center">
  <img src="icon.png" width="128" alt="Instrument Extractor icon: a guitar pick with a waveform, one bar pulled out">
</p>

# Instrument Extractor

A free desktop app for Mac and Windows that removes instruments from a song. Open an MP3 or a video, tick the parts you want gone, and save a new file without them. Use it to make backing tracks to play along with, karaoke versions, or drumless practice tracks.

It separates a song into six parts (vocals, drums, bass, guitar, piano, and everything else) and removes the ones you choose. For videos, the picture stays exactly the same and only the sound is replaced. Everything runs on your own computer, so your files are never uploaded anywhere.

<p align="center">
  <img src="screenshots/working.png" width="380" alt="Instrument Extractor removing vocals and guitar from a video">
  &nbsp;
  <img src="screenshots/done.png" width="380" alt="Instrument Extractor after saving a video without guitar">
</p>

## Download

Get the latest version from the [Releases page](../../releases/latest):

- **Mac:** `Instrument-Extractor-…-arm64.dmg` (Apple Silicon: M1 or newer)
- **Windows:** `Instrument-Extractor-Setup-….exe` (64-bit Windows 10 or 11)

## Install on Mac

1. Open the `.dmg` file and drag **Instrument Extractor** into **Applications**.
2. Open Instrument Extractor from Applications. macOS will say it can't verify the app and refuse to open it. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down to the message about Instrument Extractor, and click **Open Anyway**. Confirm with your password or Touch ID.
4. The app opens. From now on it opens normally.

macOS shows this warning because the app isn't registered with Apple, which costs a yearly fee. If macOS instead says the app "is damaged and can't be opened", open Terminal, run the command below, and open the app again:

```bash
xattr -cr "/Applications/Instrument Extractor.app"
```

## Install on Windows

1. Run `Instrument-Extractor-Setup-….exe`.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. This appears because the app isn't signed with a paid certificate.
3. Follow the installer. You can choose where to install it.
4. Open Instrument Extractor from the Start menu.

## How to use it

1. Drop an MP3, MP4, M4V or MOV file onto the window, or click to choose one.
2. Tick the instruments to remove.
3. Click **Remove and save…** and choose where to save the new file.

### Experimental: remove one guitar

Most songs with two guitars put one on the left side of the stereo mix and one on the right. Under **Experimental**, tick **Left-side guitar** or **Right-side guitar** to remove just that one and keep the other. This is the closest the app gets to separating lead from rhythm guitar.

- It works best when the two guitars are clearly panned apart, which is common in rock and pop-punk.
- The app can't tell which side is the lead. Try one side, listen, and switch if needed.
- If both guitars are in the middle, or a guitar moves between sides, the result will be partial.

The first time you use it, the app downloads its separation model (about 700 MB), so you need an internet connection once. After that it works offline.

## Good to know

- **Speed:** on an Apple M3 Pro, a 3½-minute song takes about 2½ minutes. Windows PCs process on the CPU, which is slower.
- **Memory:** processing a full song uses about 7 GB of memory. 16 GB of RAM is recommended. Computers with 8 GB will work, but slowly.
- **Guitars:** the main **Guitar** option removes every guitar. To remove only one, use the experimental side options above.
- **Quality:** results are very good for vocals, drums and bass, and good for guitar. Piano is the hardest to remove cleanly, and heavily distorted guitars can leave a little bleed.

## Support

Instrument Extractor is free, and it will stay free. I built it for my own guitar practice. If it helps yours and you'd like to say thanks, you can [buy me a coffee on Ko-fi](https://ko-fi.com/jezmaghuyop). It's completely optional.

## Credits

Instrument Extractor is free to download and use. This page hosts the downloads. The app's source code is kept in a separate private repository.

It's built on these projects:

- [audio-separator](https://github.com/nomadkaraoke/python-audio-separator) (MIT) runs the separation.
- The **BS-Roformer-SW** model by jarredou does the actual separating. Its weights are listed under a non-commercial license (CC BY-NC-SA 4.0). The app downloads the model on first use.
- [FFmpeg](https://ffmpeg.org) reads and writes the audio and video. The app includes an FFmpeg build from [ffmpeg-static](https://github.com/eugeneware/ffmpeg-static), which is licensed under the GPL. FFmpeg's source code is available at [ffmpeg.org](https://ffmpeg.org/download.html).
- [Electron](https://www.electronjs.org) provides the app window.

Found a problem? [Open an issue](../../issues) and tell me what happened.
