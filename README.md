# Glide

Control your other Windows PCs from one desktop, over your own private network. Glide sets up RustDesk and Tailscale to work together, and gives each PC a Connect button.

**[Download Glide for Windows](https://github.com/BradChadley/Glide/releases/latest/download/Glide-Setup.msi)** and install it once on each PC.

## What you need

- Windows 11, 64-bit, on each PC.
- [RustDesk](https://rustdesk.com) and [Tailscale](https://tailscale.com), each installed with its own installer. You don't have to open anything on your router.

## Good to know

- **Updates:** Devices → Updates checks Glide, RustDesk and Tailscale together. End your session first, and update Glide on both PCs before RustDesk. Glide 0.13 and newer update from there. Install anything older by hand once.
- **An update cuts your connection for a moment,** because the program restarts.
- **Windows may say the publisher is unknown.** The installer isn't signed.
- **Not fully tried on real PCs yet:** controlling several PCs, moving files, phone access, and updating RustDesk or Tailscale from Glide. Glide's automatic tests all pass.
- **Still have the old `Glide-Setup.exe` (0.12.0)?** Don't use it. Microsoft Defender flagged it, so it was taken down, and the cause was never found. The download above replaced it.

## More

[What was checked before this release](https://github.com/BradChadley/Glide/releases/latest/download/Release-verification.txt) · [All versions, with their source code](https://github.com/BradChadley/Glide/releases)

Glide is a personal project and hasn't had an outside security audit.
