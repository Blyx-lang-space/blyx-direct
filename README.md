<img src="assets/blyx.png" alt="Blyx" width="72">

# Blyx Direct

Blyx Direct is the self-hosted native compiler for the Blyx programming language. It reads one or more `.blyx` files and writes a standalone executable for Windows x64 or Linux x64. Its scanner, parser, type checker, x86-64 code generator, executable writer and native runtime are written in Blyx. [Read the compiler](compiler.blyx) · [Download the release](https://github.com/Blyx-lang-space/blyx-direct/releases/latest) · [Blyx language project](https://github.com/Rahulchaube1/blyxxxx)

## Compile your first program

Download the archive for your operating system and extract it into a fresh directory. The archive includes the compiler and the examples used below. Check the archive's SHA-256 against the release's `SHA256SUMS`. [Linux x64](https://github.com/Blyx-lang-space/blyx-direct/releases/download/v0.6.0/blyxc-direct-linux-x86_64.tar.gz) · [Windows x64](https://github.com/Blyx-lang-space/blyx-direct/releases/download/v0.6.0/blyxc-direct-windows-x86_64.zip) · [Checksums](https://github.com/Blyx-lang-space/blyx-direct/releases/download/v0.6.0/SHA256SUMS)

The first example reads a temperature in tenths of a degree. Integer division turns `235` into `23`, and a Unicode escape supplies the degree sign. [Example source](examples/annotated_readings.blyx)

```blyx
fn whole_degrees(tenths: i64) -> i64 {
    return tenths / 10;
}

fn main() {
    print!(whole_degrees(235));
    println!(" \u{00B0}C");
}
```

**Linux x64**

```sh
./blyxc check examples/annotated_readings.blyx
./blyxc build examples/annotated_readings.blyx -o reading
./reading
```

**Windows x64, in PowerShell**

```powershell
.\blyxc.exe check examples/annotated_readings.blyx
.\blyxc.exe build examples/annotated_readings.blyx -o reading.exe
.\reading.exe
```

Both print `23 °C`. Each build creates a new file, so give the output a fresh name when you repeat a build.

## Work across files

The second example defines `label` in one file and calls it in another. Supply both files in either order. The compiler checks their signatures together. [Entry point](examples/reading-labels/main.blyx) · [Label function](examples/reading-labels/labels.blyx)

```sh
./blyxc build examples/reading-labels/main.blyx examples/reading-labels/labels.blyx -o readings
./readings
```

```text
Log the reading
Review the change
```

## Choose a response with `match`

The status-policy example classifies a response code and checks the retry budget for a rate-limited request. The subject is evaluated once. The first matching arm supplies the value of the expression.

```blyx
fn response(status: i64, retries: i64) -> str {
    match status {
        200 => "accept",
        429 => match retries > 0 {
            true => "retry",
            false => "retry budget exhausted",
        },
        _ => "investigate",
    }
}
```

Patterns can be signed integer literals, UTF-8 string literals, booleans or the wildcard `_`. An integer or string match needs a final wildcard. A boolean match can cover both `true` and `false` explicitly. Arms that produce a value must agree on its type. A block can also return from the enclosing function or leave an enclosing loop.

Run `./blyxc build examples/status-policy.blyx -o policy` followed by `./policy` on Linux. In PowerShell, run `.\blyxc.exe build examples/status-policy.blyx -o policy.exe` followed by `.\policy.exe`. The example prints four lines.

```text
accept
retry
investigate
retry budget exhausted
```

## Language coverage

Direct 0.6.0 supports checked signed 64-bit arithmetic, booleans, UTF-8 strings, named functions, recursion, mutable bindings, scoped blocks, loops and conditionals. Diagnostics identify the input file by position and report the line and column. The compiler accepts up to 128 input files, 256 KiB of combined source and 1,024 functions. Floating-point arrays and machine-learning packages currently use the wider Blyx numerical toolchain. [Native language guide](https://doc.blyx-lang.space/guide/native-builds) · [Blyx playground](https://www.blyx-lang.space/play)

## Optimized integer branches and output

Build `examples/branch-count.blyx` to count eight sample delays across three intervals. Run `./blyxc build examples/branch-count.blyx -o counts` and then `./counts` on Linux. On Windows, use `.\blyxc.exe build examples/branch-count.blyx -o counts.exe` and `.\counts.exe`. The counts are 3, 3 and 2.

Direct emits shorter x86-64 instructions when an integer operand is an immediate or a local variable. A comparison feeding an `if` or `while` can branch on the processor flags directly. A comparison used as a value still produces a Blyx boolean. Signed overflow, division by zero and invalid shift counts still exit with status 4.

When a bootstrap program opens a fresh output file with `boot_output`, the runtime collects up to 4,096 bytes per write. Output already written survives a checked trap, and switching files drains the old file first. Individual `boot_write` calls on inherited streams remain visible immediately. The differential suite checks 550 numerical and branch results, 11 trap cases and five stream scenarios on each operating system.

## Iterating over signed integer ranges

```blyx
fn main() {
    for offset in 0..4 {
        println!(offset);
    }
    for mark in 9223372036854775806..=9223372036854775807 {
        println!(mark);
    }
}
```

`start..end` excludes the end. `start..=end` includes it. Both evaluate the start and then the end once, before introducing the read-only loop variable. A reversed interval is empty. An inclusive interval ending at the largest signed integer terminates after printing that value. Use `break` to leave the nearest loop and `continue` to advance it.

The range-windows example finds the starting rows of complete four-row windows in a 16-row dataset with a stride of four. Run `./blyxc build examples/range-windows.blyx -o windows` and then `./windows` on Linux. On Windows, run `.\blyxc.exe build examples/range-windows.blyx -o windows.exe` and then `.\windows.exe`. It prints 0, 4, 8 and 12, followed by the largest signed endpoint.

The compiler reuses space in a function's stack frame as each block goes out of scope. Temporary values from two sequential blocks can occupy the same slot. Nested blocks keep their simultaneously live values in separate slots.

## Working with integer words

Use binary, octal and hexadecimal literal prefixes (`0b`, `0o`, `0x`), underscore grouping and the optional `i64` suffix for word layouts. The operators `&`, `|` and `^` combine flags. The operators `<<` and `>>` accept counts from 0 through 63. Left shifts discard high bits and right shifts preserve the sign. A count outside that range exits with status 4. The packed-reading example uses these operations to recover channel 10 and reading 300 from a single word. [Run the packed-reading example](examples/packed-reading.blyx)

## Rebuild the compiler from its own source

The release archive contains both `compiler.blyx` and the native compiler that builds it. Run these commands inside a freshly extracted Linux archive.

```sh
./blyxc build compiler.blyx -o next
./next build compiler.blyx -o again
cmp blyxc next && cmp next again
```

On Windows, use `.\blyxc.exe` and `.\next.exe` for the two builds, choose `next.exe` and `again.exe` as the outputs, and compare with `Get-FileHash .\blyxc.exe, .\next.exe, .\again.exe`.

CI starts with a checksum-pinned Direct 0.5.0 executable, rebuilds three generations with an empty `PATH`, compares the last two and runs the examples and regression programs. On a release tag, each target additionally verifies its rebuilt compiler byte for byte against the language project's download. Both repositories publish identical compiler archives and matching desktop editor packages. The historical first bootstrap seed used Rust. [CI workflow](.github/workflows/self-host.yml) · [Language project release](https://github.com/Rahulchaube1/blyxxxx/releases/tag/direct-v0.6.0)

## Install and contribute

The desktop editor bundles the native compiler for each supported platform. Blyx Nest lists the command-line installers. To report an unexpected result, include the smallest program that shows it, your operating system, the output of `blyxc --version`, and what you expected. [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=RahulChaube.blyx-direct) · [Open VSX](https://open-vsx.org/extension/RahulChaube/blyx-direct) · [Blyx Nest](https://nest.blyx-lang.space/tools/blyxc_direct.html) · [Compiler issues](https://github.com/Blyx-lang-space/blyx-direct/issues)

<!-- blyx-repository-traffic -->
## Repository traffic

The chart shows visits and clones reported by GitHub for this repository. Open it to see the reporting period and how the counts are collected.

[![GitHub traffic for Blyx Direct](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-direct.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-direct)

## License and maintainer

Blyx Direct is available under the [MIT License](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), at your option.

Rahul Chaube created Blyx. Sponsorship supports compiler development, package testing and the open handbook. [Rahul on GitHub](https://github.com/Rahulchaube1) · [Rahul on LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
