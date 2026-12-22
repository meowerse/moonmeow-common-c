# moonmeow-common-c - agent rules

Fork of `moonlight-stream/moonlight-common-c` (GameStream protocol core, C), used as a
submodule by `moonmeow` at `app/src/main/jni/moonlight-core/moonlight-common-c`. Change it
only for a protocol feature that has no Java-layer route.

## Branches

- `meow` is the default branch and the only one the pin follows. `master` mirrors upstream.
- Never rebase `meow` and never force-push it: the parent's pin must stay reachable.
- Sync with a plain merge: `git remote add real https://github.com/moonlight-stream/moonlight-common-c.git`
  (if absent), `git fetch real --prune`, `git checkout meow`, `git merge real/master`,
  `git push origin meow`. Never `--ours`/`--theirs`; read both sides. A conflict in the
  public API below is an API decision, not formatting.

## What we added

Public API in `src/Limelight.h`: `LiSendViewportEvent`, `LiSendViewportEventForced`,
`ConnListenerSetViewport`, `ConnListenerSetViewportV2`, `LiSendCursorSubscribe`,
`ConnListenerCursorPosition`, `LiSendReceiverReport`, `ConnListenerBitrateApplied`,
`LiGetMeowVideoNetworkStats`, plus `LiSendExecServerCmd` and `LiSendEmptyPayload`
(called by moonmeow's JNI).

Wire contract: `docs/meow-protocol.md` (control types `0x3003` to `0x3005`, little endian,
encrypted Gen 7 table only). Codecs are pure functions in `src/MeowProtocol.h`. Change doc
and codecs together. The host side lives in `sunmeow` (`src/meow/`), which pins upstream
common-c and implements the wire itself, so keep it in step.

## Build and test

```bash
make -C tests/meow                         # codec tests, ASan/UBSan
python3 tools/check-packet-type-tables.py  # packetTypesGen* tables stay aligned
git submodule update --init --recursive    # enet, nanors: needed for the CMake build
```

CI (`.github/workflows/ci.yml`) runs both checks and the CMake build. A new message needs a
codec test in `tests/meow/`. After a change, merge to `meow`, bump the pin in `moonmeow`
and rebuild there (JNI binds by name). Keep `enet/` at the bundled version: no system libenet.
