# Radium

A small, fast game launcher for Windows and Linux. It brings your Steam, Epic
and GOG games together with everything else you play, in one library.

This is where Radium's finished programs are published. Radium looks here for
its updates.

## Download

| System | Program |
| --- | --- |
| Windows 10 and 11, 64-bit | [radium.exe](https://github.com/Aionah/radium-releases/releases/latest/download/radium.exe) |
| Linux, x86-64 | [radium-linux-x86_64](https://github.com/Aionah/radium-releases/releases/latest/download/radium-linux-x86_64) |

1. Put it in a folder of its own that you can write to, such as
   `Documents\Radium`, so it can update itself.
2. Run it. On Linux, first make it executable: `chmod +x radium-linux-x86_64`.

There is no installer. [All releases](https://github.com/Aionah/radium-releases/releases)
says what is new in each version.

`radium-torrents` is a helper for downloading torrents. Radium gets it by
itself when you turn torrents on, so there is no need to download it.

## Is it safe?

Radium is not code-signed yet, so Windows may show a SmartScreen warning the
first time. To run it, choose **More info**, then **Run anyway**.

Every release has a `SHA256SUMS.txt`. To check your download on Windows, run
this and compare the result with the line for `radium.exe`:

```powershell
Get-FileHash radium.exe
```
