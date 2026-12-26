# Streamary: LGPL source code

[Streamary](https://streamary.app) is a video player for your own IPTV playlists, for Windows, Android phones and tablets, and Android TV. It uses **libVLC** and the libraries it bundles (FFmpeg and others), built by us under the **GNU Lesser General Public License, version 2.1 only** (no GPL or LGPLv3 parts). This repository is how we meet that licence:

- **the exact source code** of every libVLC build we ship, with our changes and the scripts that build it (see *Releases*);
- **how to rebuild it** (`build-kit/`);
- **how to replace libVLC in Streamary** with your own build (below).

Streamary's own code is not here; it isn't covered by the LGPL. The licence texts and the list of libraries are also in the app (About > licences) and at [streamary.app/en/licenses](https://streamary.app/en/licenses/).

## Which source matches which app version

Each [release](../../releases) of this repository names the Streamary versions it applies to and carries:

| File | What it is |
|---|---|
| `vlc-<version>-<commit>.tar.gz` | VLC's source at the exact commit we built (from `git archive`) |
| `*-local-changes.diff` | every change to that source made by our build (our patches in `build-kit/patches` and the build script's edits) |
| `contrib-tarballs-<platform>.tar` | the source archives of every third-party library VLC's build downloaded (FFmpeg, and the others listed in the app's notices) |
| `libvlcjni-<commit>.tar.gz` + diff | Android: VideoLAN's libvlcjni build system at the exact commit, and our change to it |
| `SHA256SUMS` | checksums of all the above |

**Release `libvlc-2026-12`** applies to Streamary from 0.40 on, Windows and Android (until a newer release is listed). It adds patches 0006 to 0009 (Windows' decoder gives its memory back; stopping doesn't play out the sound; on Android, live channels and early pictures on the video's own layer) and Android for 32 bits. The third-party archives are those of `libvlc-2026-10`, so they are not repeated here:

- **Windows x64:** VLC 3.0.23 (commit `578d28f6c9f2379164516e689418f92ac74a3445`) with patches 0001, 0002 and 0004 to 0007 (`vlc-3.0.23-win64-local-changes.diff`), built in VideoLAN's image `registry.videolan.org/vlc-debian-win64-3.0:20251208092116` (`sha256:ef9cab24b7f16cf223c0562b21f7a5f5f62294dcb88b0b704ef3d3c8682918f4`).
- **Android (arm64-v8a, x86_64):** libvlcjni commit `0b8dc65efb203c86a0476bc337ddd99ecf1c0ef6` with VLC `3.0.24-40-g0b7a323ba3` (patches 0001-0005 as commits) and patches 0007 to 0009 (`vlc-android-local-changes.diff`), built in VideoLAN's image `registry.videolan.org/vlc-debian-android:20260611225331` (`sha256:5f041ff50465aea803b93855d463f4b98f1d9f3be6628e304af2bf3fded6f98e`).
- **Android (armeabi-v7a):** the same sources, built with `./buildsystem/compile-libvlc.sh -a armeabi-v7a --release --license a` in VideoLAN's image `registry.videolan.org/vlc-debian-android-3.0:20260701183656` (`sha256:b3bc028e3c7cb62d2f9910487a8835c02c13c5d2d8dcf09156dd09dd6f2eddca`); the image above can't build 32 bits.

**Release `libvlc-2026-11`** applies to Streamary 0.28 to 0.39, Windows and Android. It adds patch `0005-subtitles-mojibake.patch` (subtitle text that was encoded to UTF-8 twice, such as "Ã©" for "é", is shown correctly); the third-party archives are byte-identical to those in `libvlc-2026-10`, so they are not repeated here:

- **Windows x64:** VLC 3.0.23 (commit `578d28f6c9f2379164516e689418f92ac74a3445`) with patches 0001, 0002, 0004 and 0005 (`vlc-3.0.23-win64-local-changes.diff`; only the subtitle plugins were rebuilt), built in VideoLAN's image `registry.videolan.org/vlc-debian-win64-3.0:20251208092116` (`sha256:ef9cab24b7f16cf223c0562b21f7a5f5f62294dcb88b0b704ef3d3c8682918f4`).
- **Android (arm64-v8a, x86_64):** libvlcjni commit `0b8dc65efb203c86a0476bc337ddd99ecf1c0ef6` with VLC `3.0.24-40-g0b7a323ba3` (patches 0001-0005 as commits; 0002 and 0004 change only the Windows decoder, which Android doesn't build), built in VideoLAN's image `registry.videolan.org/vlc-debian-android:20260611225331` (`sha256:5f041ff50465aea803b93855d463f4b98f1d9f3be6628e304af2bf3fded6f98e`).

**Release `libvlc-2026-10b`** applies to the Windows version of Streamary 0.24 to 0.27. It is the Windows build below with one more patch, `0004-mft-aac-configuration.patch` (Windows' AAC decoder gets the stream's configuration, so HE-AAC plays with sound); the VLC source, the image and the third-party archives are the same:

- **Windows x64:** VLC 3.0.23 (commit `578d28f6c9f2379164516e689418f92ac74a3445`) with patches 0001, 0002 and 0004, built in VideoLAN's image `registry.videolan.org/vlc-debian-win64-3.0:20251208092116` (`sha256:ef9cab24b7f16cf223c0562b21f7a5f5f62294dcb88b0b704ef3d3c8682918f4`).

**Release `libvlc-2026-10`** applies to the Windows version of Streamary 0.3 to 0.23, and to the Android version of 0.3 to 0.27:

- **Windows x64:** VLC 3.0.23 (commit `578d28f6c9f2379164516e689418f92ac74a3445`), built in VideoLAN's image `registry.videolan.org/vlc-debian-win64-3.0:20251208092116` (`sha256:ef9cab24b7f16cf223c0562b21f7a5f5f62294dcb88b0b704ef3d3c8682918f4`).
- **Android (arm64-v8a, x86_64):** libvlcjni commit `0b8dc65efb203c86a0476bc337ddd99ecf1c0ef6` with VLC `3.0.24-37-gaec0d4b715` (commit `aec0d4b715e55a799a8618749a66744a492404e8`), built in VideoLAN's image `registry.videolan.org/vlc-debian-android:20260611225331` (`sha256:5f041ff50465aea803b93855d463f4b98f1d9f3be6628e304af2bf3fded6f98e`).

We keep every release here for at least three years after the last Streamary version that used it was distributed. If a file is ever missing, write to **suporte@streamary.app** and we will send it at no charge beyond the cost of delivery.

## Rebuilding

`build-kit/README.md` explains the whole build (Docker, the configure options that keep it LGPL 2.1 only, the patches, stripping, and the licence notices). In short:

- `build-kit/build-win64.sh`: Windows x64 in VideoLAN's win64 image;
- `build-kit/build-android.sh`: Android with libvlcjni in VideoLAN's Android image;
- `build-kit/patches/`: our nine patches (deinterlacing without yadif, Media Foundation platform decoders on Windows, MediaCodec output to memory on Android, the AAC configuration for Windows' decoder, subtitles encoded to UTF-8 twice, the memory of Windows' decoder, stopping at once, live channels and early pictures on Android).

The scripts expect the source archives above, or download the same versions themselves.

## Replacing libVLC in Streamary

The LGPL lets you run Streamary with a modified libVLC. The libraries are separate files in the app:

| Platform | Files |
|---|---|
| Windows, from 0.40 on | `vlc\libvlc.dll`, `libvlccore.dll` and the `plugins\` folder next to them, beside `streamary.exe` |
| Windows, up to 0.39 | `Streamary\Plugins\VlcMedia\ThirdParty\vlc\Win64\libvlc.dll`, `libvlccore.dll` and the `plugins\` folder next to them |
| Android | `lib/arm64-v8a/libvlc.so` (also `lib/x86_64/libvlc.so`, and from 0.40 on `lib/armeabi-v7a/libvlc.so`) inside the APK |

Your build must keep libVLC 3.0's programming interface (the app calls it as a shared library).

### Windows (Microsoft Store version)

Store apps install into a read-only, signed folder, so you run your own copy instead:

1. Turn on **Developer Mode** (Settings > System > For developers).
2. Copy Streamary's installation folder (`C:\Program Files\WindowsApps\PedroViestel.Streamary_<version>_x64__<id>`; you may need to take ownership of `WindowsApps` to read it) to a folder of your own, for example `C:\Streamary-custom`.
3. In the copy, delete `AppxSignature.p7x`, `AppxBlockMap.xml` and `AppxMetadata\` (if present), then replace `libvlc.dll`, `libvlccore.dll` and `plugins\` with your build.
4. Uninstall the Store version (your Lists and settings in `%LOCALAPPDATA%` are kept), then in PowerShell: `Add-AppxPackage -Register C:\Streamary-custom\AppxManifest.xml`.

Store purchases are tied to the Store's signed package; a self-registered copy runs the free version. If you'd rather not copy from `WindowsApps`, ask us at suporte@streamary.app for the unsigned package of the version you have.

### Android (Google Play version)

1. Get the installed APKs: `adb shell pm path com.streamary.app`, then `adb pull` each path (a base APK and split APKs).
2. In the split that contains `lib/<abi>/libvlc.so`, replace that file with your build (an APK is a ZIP file; keep the library uncompressed and page-aligned with `zipalign -p 4`).
3. Re-sign **all** the APKs with the same key of your own (`apksigner sign --ks <your key> <apk>`).
4. Uninstall the Play version, then `adb install-multiple <all the APKs>`.

A copy signed with your key can't use Google Play purchases or Google sign-in (both check the app's signature), so it runs as the free version without Drive sync.

## Licence of this repository

The patches in `build-kit/patches/` change LGPL code and are under the GNU LGPL 2.1 or later, like the files they change. Our build scripts are under the MIT licence. The source archives in the releases keep their own licences, as stated inside them.
