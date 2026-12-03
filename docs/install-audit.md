# mehshell install audit

No mismatch found for v0.2.7 (checked at `19e9291`). The [README](../README.md#L7) taps `bromigos-org/tap` and installs `mehshell`, the same tap and formula named in [CI's fully qualified install command](../.github/workflows/formula.yml#L24). The [generated Mehshell formula](../mehshell.rb#L5) installs the `mehshell` executable on Intel and ARM macOS and on 64-bit Intel and ARM Linux. That matches the executable named in the [zsh startup example](../README.md#L14). The formula does not define the `init zsh` subcommand, which was outside this static comparison.
