# luau-src
[![Build Status]][github-actions]

[Build Status]: https://github.com/mlua-rs/luau-src-rs/workflows/CI/badge.svg
[github-actions]: https://github.com/mlua-rs/luau-src-rs/actions

This crate contains the sources of [Luau] and logic to build them.
Intended to be consumed by the [mlua-sys] crate.

[Luau]: https://github.com/luau-lang/luau
[mlua-sys]: https://crates.io/crates/mlua-sys

# Deterministic hashing of object keys (fork patch)

This fork changes how Luau hashes tables, functions, userdata, buffers and threads when they are used as table keys.
Upstream hashes them by their address, so the iteration order of `next`/`pairs` over such keys can change between runs
(it depends on the allocator and on when the GC runs). Here each of these objects gets a creation number (`objid`)
from a per-state counter (`global_State::nextobjid`), and the hash uses that number instead of the address.
The iteration order then depends only on the order in which objects were created.

Strings, numbers, booleans, vectors and light userdata hash as before. Weak tables are not covered: their contents
still depend on GC timing.

Cost: 8 more bytes per table, function, buffer and thread, and 16 more bytes per userdata header (the userdata data
offset moves from 16 to 32 to keep its 16 byte alignment).

Files touched (all under `luau/VM/src`):

- `lobject.h`, `lstate.h`: the `objid` fields and the `nextobjid` counter.
- `ltable.cpp`, `lfunc.cpp`, `ludata.cpp`, `lbuffer.cpp`, `lstate.cpp`: assign `objid` when an object is created.
  `lua_newstate` resets the counter to 0 and gives the main thread the first number. `luaB_newbuffer` has two
  allocation paths (`LuauBufferSweep`); both assign `objid`.
- `ltable.cpp`: `hashgco` hashes by `objid` (MurmurHash3 finalizer); `mainposition` and
  `mainpositiontagged<LUA_TGCO>` use it.
- `lmem.cpp`: the struct size `static_assert`s.

To rebase on a newer Luau: start from the new upstream release tag, re-apply this patch (`git cherry-pick` or by hand),
make sure every allocation site for the types above assigns `objid` (every `luaC_init` call for
`LUA_TTABLE`, `LUA_TFUNCTION`, `LUA_TUSERDATA`, `LUA_TBUFFER` and `LUA_TTHREAD`, including both sides of any feature
flag), update the `static_assert`s in `lmem.cpp`, and run
`cargo test --manifest-path testcrate/Cargo.toml`.

# License

This project is licensed under [MIT license](http://opensource.org/licenses/MIT)
