<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://dogmatiq.io/res/img/dynamic/repo/cosyne/banner/dark.svg">
  <img alt="Dogmatiq cosyne" src="https://dogmatiq.io/res/img/dynamic/repo/cosyne/banner/light.svg" height="44">
</picture>

Cosyne provides [context](https://pkg.go.dev/context/?tab=doc)-aware
synchronization primitives for Go.

[![API reference](https://dogmatiq.io/res/img/dynamic/repo/cosyne/badge/docs.svg)](https://pkg.go.dev/github.com/dogmatiq/cosyne)
[![Latest version](https://dogmatiq.io/res/img/dynamic/repo/cosyne/badge/semver.svg)](https://github.com/dogmatiq/cosyne/releases)
[![Build status](https://dogmatiq.io/res/img/dynamic/repo/cosyne/badge/build.svg)](https://github.com/dogmatiq/cosyne/actions/workflows/ci.yml)
[![Code coverage](https://dogmatiq.io/res/img/dynamic/repo/cosyne/badge/coverage.svg)](https://codecov.io/github/dogmatiq/cosyne)

</div>

Each primitive can be waited for with a `context.Context`, and `Signal`, `Latch`
and `Future` can also be used in a `select` statement.

| Type            | Purpose                                                                    |
| --------------- | -------------------------------------------------------------------------- |
| `Signal`        | Notifies a waiting goroutine; repeated notifications coalesce.             |
| `Latch`         | A one-way flag that unblocks all waiters when set.                         |
| `Future[T]`     | A value that is stored at most once, and may not be available yet.         |
| `Observable[T]` | An atomic value that readers can observe for changes.                      |
| `Once`          | A variant of `sync.Once` that can fail, and can stop waiting for its turn. |
| `Mutex`         | A variant of `sync.Mutex` that can stop waiting for its turn.              |

`Signal`, `Latch`, `Future` and `Observable` also have read-only and write-only
views, such as `LatchR` and `LatchW`, for handing out just one side of a value.
