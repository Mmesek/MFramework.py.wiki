Minimal project structure:
```
root |
     |   # Code files
     | - bot |
     |       |   # Anything in this directory will be loaded on startup
     |       | - commands.py
     |   # Localization files are stored here
     | - locale
     |   # Bot configuration file
     | - secrets.ini
```

- `secrets.ini` can be anywhere else as long as location is provided by `--cfg=PATH_TO_CONFIG` while launching
- `bot` same as above, as long as location is specified while launching
- `locale` is currently required even if not used (This requirement most likely will change)
