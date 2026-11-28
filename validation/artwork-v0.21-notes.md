# Artwork scheduling checks, v0.21

The source change separates eligibility to start a cold decode from continuation of a running job. Navigation still defers a new source decode, but does not discard partially read/decoded images or a just-completed image. Disk hits are eligible while navigation is held. Cold misses are parked until quiet, avoiding repeated cache-file misses every frame. The worker remains lower-priority than the UI/audio and yields at approximately 2 ms checkpoints.

Host reproduction:

```sh
cc -std=gnu11 -g -fsanitize=address,undefined -Itests/cache_mock -Isrc tests/thumb_lifecycle_test.c src/thumb_store.c src/core.c src/fs.c src/theme.c -lpthread -lm -o /tmp/thumb-life
/tmp/thumb-life
```

This executes the actual cache worker with mocked PSP scheduling/drawing and a delayed fake image decoder. It explicitly checks cache hits while navigation is held and retained pixels when moving during the delayed decode. PPSSPP tests use real JPEG decoding and synthetic audio. Neither measures PSP Go storage or decode speed. These are build/regression checks, not proof that hardware lag is resolved. The current hardware symptom has not been reproduced locally; JOE_MUSIC_LOG.txt can distinguish cache misses/write errors if it persists.
