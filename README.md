# Mini-Chromium

Single-script installer for **Ungoogled Chromium in Docker** on an Ubuntu VPS.

## What it does

- Installs Docker (if missing) and runs Chromium as a container.
- Chromium is accessible from any modern web browser — no desktop environment needed on the VPS.
- Access: HTTP on port **3010**, HTTPS on port **3011**.
- Login uses a **random username & password** generated at install time.
- RAM-optimized for small VPS instances.

## Requirements

- Ubuntu 20.04 / 22.04 / 24.04 (fresh VPS recommended)
- Root access

## Usage

```bash
chmod +x install_chromium.sh
./install_chromium.sh
```

Follow the on-screen prompts. At the end the script prints the access URL and the generated credentials — save them.

## License

MIT — see [LICENSE](LICENSE).
