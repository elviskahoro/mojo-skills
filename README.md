# mojo-skills

Agent skills for writing, testing and porting Mojo, distilled from porting Charm's TUI libraries to Mojo 1.2.

```bash
npx skills add elviskahoro/mojo-skills
```

| Skill | Use for |
| --- | --- |
| mojo-gotchas | Mojo 1.2 syntax changes, JIT crashes, no globals |
| mojo-lifetimes-threads-ffi | Destruction order, keepalives, threads, pty EIO |
| mojo-testing | TestSuite layout, timeouts, sharded runner |
| mojo-compile-time | `@no_inline` lifecycle methods for big structs |
| mojo-ci-sandbox | pixi pinning, Linux sandbox, CI hygiene (RWX notes) |
| mojo-port-from-go | Golden-driven Go-to-Mojo porting |

Verified against Mojo 1.2.0; re-check on newer versions.
