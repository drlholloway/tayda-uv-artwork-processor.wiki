# Installation

`tayda-uv` is a single Go binary with no runtime dependencies. There are no packaged releases yet; build it from source, which takes a few seconds.

## Requirements

- [Go](https://go.dev/dl/) 1.26 or newer. On macOS, `brew install go` works.
- Git.

## Build and install

```sh
git clone https://github.com/drlholloway/tayda-uv-artwork-processor.git
cd tayda-uv-artwork-processor
go install ./cmd/tayda-uv
```

`go install` puts the binary in `~/go/bin`. If that directory is not on your PATH, add it:

```sh
# zsh (macOS default)
echo 'export PATH="$HOME/go/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# bash
echo 'export PATH="$HOME/go/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

Check it works:

```sh
tayda-uv enclosures
```

```
125B
1590A
1590B
1590BB
1590BB2
1590D
1590DD
1590XX
```

## Building a local binary instead

If you would rather not touch your PATH, build into the repo directory and run it from there:

```sh
go build -o tayda-uv ./cmd/tayda-uv
./tayda-uv enclosures
```

## macOS note

Homebrew installs Go at `/opt/homebrew/bin/go`. That is on the PATH of a normal login shell, but not always of scripts or editors launched other ways. If `go` is "not found" from a script, call it by its full path or prepend `/opt/homebrew/bin` to PATH for that command.

## Updating

```sh
cd tayda-uv-artwork-processor
git pull
go install ./cmd/tayda-uv
```

Worth doing whenever Tayda revises their guide: the artboard table is transcribed from it and is the reason the tool exists.

## Uninstalling

Delete `~/go/bin/tayda-uv`. The tool writes no configuration or cache files anywhere.
