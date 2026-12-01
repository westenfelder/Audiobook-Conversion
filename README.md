# Audiobook-Conversion
Convert an audiobook with multiple .mp3 files to a single .m4b file

## Prereqs
- Install `doctl` and authenticate
- Update `SSH_KEY_ID` in convert.sh
- Single directory containing sub-dirs with books
- Each sub-dir must be named Author - Title (J.R.R. Tolkien - The Hobbit)
- Each sub-dir must contain .mp3 files with track number metadata

## Run
```bash
./convert.sh > convert.log 2>&1 &
tail -f convert.log
# Each sub-dir will be converted to "Title - Author.m4b"
```

## Extra
```bash
# Fix .m4b errors locally with kid3
apt install kid3
kid3 --version
# Clear VLC cover art cache with
rm -rf ~/snap/vlc/common/.cache/vlc/art
```

