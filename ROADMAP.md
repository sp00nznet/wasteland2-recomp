# Roadmap

## Next
- **Play on from Ranger Citadel**: combat, saving and the rest of the game have
  not been tried.
- **The serialization-layout warning** Unity logs for five behaviors:
  netrecomp's field list is 28 bytes longer than the data.

## Later
- **The 11 methods that don't lift**: P/Invokes whose parameters netrecomp
  doesn't marshal (`StringBuilder` in four, Console structs, one Steamworks UGC
  struct). That is netrecomp runtime work.
- **The Director's Cut**: a separate Unity 5 build, not supported.

## Out of scope
- Shipping Wasteland 2's files or anything generated from them (lifted C, the
  built `mono.dll`, decompiled source): you build from your own copy.
