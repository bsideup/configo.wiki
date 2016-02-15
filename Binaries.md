## Option 1. Prebuilt binaries
Precompiled release binaries are available as GitHub releases at https://github.com/zeroturnaround/configo/releases/latest.

## Option 2. Latest binaries from CircleCI
Precompiled binaries for the latest build are available as CircleCI artifacts at https://circleci.com/gh/zeroturnaround/configo/tree/master.

## Option 3. Build it yourself (with Docker)
If you have Docker installed, run this command to build binaries for all platforms:

```bash
$ docker run -it --rm -v "$PWD":/go/src/github.com/zeroturnaround/configo \
  -w /go/src/github.com/zeroturnaround/configo golang:1.5 make bootstrap build_all
```

## Option 4. Build it yourself (without Docker)
You need to have Golang 1.5 and GNU Make installed if you want to build **Configo**.

```bash
$ make bootstrap build_all
```

Binaries for each platform will be available in the `/bin/` folder:
```
$ tree bin/
bin/
├── configo.darwin-amd64
├── configo.linux-amd64
└── configo.windows-amd64

0 directories, 3 files
```