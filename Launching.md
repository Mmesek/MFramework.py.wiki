```sh
python3.10 -m MFramework bot --log=INFO
```

- `-m MFramework` - indicates that Python should launch MFramework's `__main__.py` in current working directory
- `bot` - This indicates directory to with bot's code to load. Relative to current working directory. Can contain multiple directories as well: `bot extra third_dir_to_load`. Files in all directories will be loaded recursively.
- `--log` - This flag enables logging on MFramework, `--log=INFO` sets logging to only INFO or above