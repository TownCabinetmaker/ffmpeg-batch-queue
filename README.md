# ffmpeg-batch-queue

Runs a list of ffmpeg conversions in order, keeps going when one file fails, and prints a summary at the end.

## Usage

```
batch-queue jobs.txt --preset h264-1080
batch-queue --dir in/ --out out/ --crf 22
batch-queue jobs.txt --dry-run
```

## Job file

One line per file: `input|output|preset`. Blank lines and `#` comments are ignored.

## Presets

| Name | Codec | Notes |
|---|---|---|
| h264-1080 | libx264 | crf 22, aac 128k |
| h265-1080 | libx265 | crf 24, slower |
| audio-only | aac | strips video |

## Output

```
ok      a.mp4 -> out/a.mp4      128 MB  01:42
FAIL    b.mkv  -> out/b.mp4      nothing encoded
ok      c.mov -> out/c.mp4       64 MB  00:51

2 ok, 1 failed
```

## Notes

- Failures keep the stderr tail in `out/_errors.log`.
- Progress prints one line per file, not per frame.

## License

MIT
