PICRE uses **FFmpeg** to process video files. In particular, FFmpeg is required by the _**Playblast Manager**_for video processing and by the _**Playblast Reviewer**_ to combine selected playblasts into a single context review.

FFmpeg is an external dependency and is **not included with PICRE**.

Before installing PICRE, FFmpeg must be:

1. Installed on the user's computer.
2. Available in the **PATH used by Maya**.

## Why does FFmpeg need to be in Maya's PATH?

PiCRE launches FFmpeg from Python as an external command.

This means that installing FFmpeg on the computer is not enough by itself. Maya must also be able to find the `ffmpeg` executable.

A useful way to think about this is:

```text
Operating System
       │
       ▼
   FFmpeg installed
       │
       ▼
   System PATH
       │
       ▼
      Maya
       │
       ▼
      PiCRE
       │
       ▼
   FFmpeg command
```

If Maya cannot find FFmpeg, PiCRE cannot perform the operations that depend on it.

For example, if FFmpeg is not available to Maya, an error similar to:

```text
[Errno 2] No such file or directory: 'ffmpeg'
```

may be displayed.

---

# Installing FFmpeg

The installation process depends on the operating system.

The official FFmpeg website provides download links for Windows builds, macOS builds and Linux packages:

[[FFmpeg Downloads](https://ffmpeg.org/download.html?utm_source=chatgpt.com)](https://ffmpeg.org/download.html?utm_source=chatgpt.com)

## Windows

Download a Windows build of FFmpeg and extract it to a suitable location.

For example:

```text
C:\ffmpeg\
├── bin\
│   └── ffmpeg.exe
└── ...
```

The directory containing `ffmpeg.exe` must be added to the Windows `PATH`.

For the example above, add:

```text
C:\ffmpeg\bin
```

to the PATH environment variable.

After modifying the PATH, **restart Maya** so that Maya receives the updated environment.

### Verify the installation

Open Command Prompt and run:

```bash
ffmpeg -version
```

If FFmpeg is correctly installed and available through PATH, the command should return information about the installed FFmpeg version.

Then restart Maya and test FFmpeg from the Maya Script Editor:

```python
import shutil

print(shutil.which("ffmpeg"))
```

If everything is configured correctly, this should print the path to `ffmpeg.exe`.

---

## macOS

There are several ways to install FFmpeg on macOS.

One common option is Homebrew.

If Homebrew is installed, run:

```bash
brew install ffmpeg
```

After installation, verify it from Terminal:

```bash
ffmpeg -version
```

You can also check where the executable is located:

```bash
which ffmpeg
```

For example, on Apple Silicon Macs it may be located at:

```text
/opt/homebrew/bin/ffmpeg
```

On Intel Macs, it may instead be located under:

```text
/usr/local/bin/ffmpeg
```

### Important: Maya must be able to find FFmpeg

It is possible for FFmpeg to work in Terminal but not be available inside Maya.

This can happen because Maya may have been launched with a different environment, particularly when Maya is launched from the GUI rather than from a terminal.

Verify the PATH from Maya itself:

```python
import os

print(os.environ.get("PATH"))
```

Then check whether Python can locate FFmpeg:

```python
import shutil

print(shutil.which("ffmpeg"))
```

The second command should return the path to the FFmpeg executable.

If it returns:

```text
None
```

Maya cannot currently find FFmpeg through its PATH.

In this situation, make sure the directory containing `ffmpeg` is included in Maya's PATH before launching Maya.

---

## Linux

FFmpeg is available through the package manager of most Linux distributions.

For example, on Debian/Ubuntu-based systems:

```bash
sudo apt update
sudo apt install ffmpeg
```

Then verify the installation:

```bash
ffmpeg -version
```

You can also locate the executable with:

```bash
which ffmpeg
```

As with Windows and macOS, Maya must be able to find the executable through its PATH.

From the Maya Script Editor:

```python
import shutil

print(shutil.which("ffmpeg"))
```

The command should return the path to the FFmpeg executable.

---

# Verifying FFmpeg from Maya

Regardless of the operating system, the most important test is to check FFmpeg **from inside Maya**.

Open the Maya Script Editor and run:

```python
import shutil

print(shutil.which("ffmpeg"))
```

### Correct configuration

If FFmpeg is correctly configured, you should see a path similar to:

```text
Windows:
C:\ffmpeg\bin\ffmpeg.exe

macOS:
/opt/homebrew/bin/ffmpeg

Linux:
/usr/bin/ffmpeg
```

### Incorrect configuration

If the result is:

```text
None
```

Maya cannot find FFmpeg.

PiCRE will therefore not be able to use FFmpeg until its PATH is correctly configured.

---

# Troubleshooting

### FFmpeg works in Terminal/Command Prompt but not in Maya

This usually means that FFmpeg is installed correctly but **Maya's environment does not contain the directory where FFmpeg is installed**.

Check the PATH from inside Maya:

```python
import os

print(os.environ.get("PATH"))
```

Then check:

```python
import shutil

print(shutil.which("ffmpeg"))
```

If `shutil.which("ffmpeg")` returns `None`, configure the PATH so that Maya can access FFmpeg and restart Maya.

### I installed FFmpeg but PiCRE still reports that it cannot find it

First verify:

```python
import shutil

print(shutil.which("ffmpeg"))
```

If this returns `None`, the issue is with FFmpeg's PATH configuration rather than PiCRE itself.

### Do I need to install FFmpeg separately for every Maya version?

No. FFmpeg is installed on the operating system rather than inside Maya.

However, **each Maya installation must be able to access the FFmpeg executable through its environment**.

---

# FFmpeg Version

PiCRE requires a working FFmpeg installation rather than a specific operating-system-specific installation method.

For the latest available FFmpeg release and platform-specific download options, refer to the official FFmpeg website:

[[FFmpeg Official Website](https://ffmpeg.org/?utm_source=chatgpt.com)](https://ffmpeg.org/?utm_source=chatgpt.com)

The FFmpeg project currently provides platform-specific options for Windows, macOS and Linux.