# upload-artifact

A drop-in replacement for `actions/upload-artifact`, several times faster: the same inputs, the same
outputs, and an ordinary zip that the stock actions, `gh run download` and the browser read.

```diff
- - uses: actions/upload-artifact@v7
+ - uses: company-play/upload-artifact@v1.0.0
```

This repository is a release of [fast-artifact](https://github.com/company-play/fast-artifact): the
action's definition, the file that starts it, and its binaries for Linux and macOS, x64 and
arm64. The source, the benchmark and its numbers are there.

Built by [Play Compute](https://compute.play.fast): GitHub Actions runners you switch to by
changing `runs-on`, billed per millisecond.
