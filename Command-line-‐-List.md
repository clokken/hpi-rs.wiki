# List command

- Command: `list`
- Alias: `l`
- Usage: `hpi list <PATH_TO_HPI_FILE> [options]`
- Optional params:
  - `--only-files` or `-of`
  - `--only-dirs` or `-od`
  - `--match <PATTERN>` or `-m <PATTERN>`
  - `--regex <REGEX>` or `-r <REGEX>`

## Basic usage

### Example 1:

List all files and directories inside `data.hpi`
(Note: listed directories will always end with a forward slash "/")
```sh
hpi list data.hpi
```

## Filter only files:

- Flag: `--only-files`
- Alias: `-of`

### Example 1:

List all files inside data.hpi (directories are still traversed but omitted from the output)
```sh
hpi list data.hpi --only-files
```

## Filter only directories:

- Flag: `--only-dirs`
- Alias: `-od`

### Example 1:

```sh
hpi list data.hpi --only-dirs
```

## Filter with basic pattern matching

- Flag: `--match "<PATTERN>"`
- Alias: `-m "<PATTERN>"`

Check this page for syntax details: [https://crates.io/crates/glob-match](https://crates.io/crates/glob-match)

### Example 1:

List only the files and directories present at the "/anims/buildpic" directory:
```sh
hpi list data.hpi --match "/anims/buildpic/*"
```

### Example 2:

List only the the files ending with ".tdf" in any directory:
```sh
hpi list data.hpi --match "**/*.tdf" --only-files
```

## Filter with regular expressions (RegEx)
- Flag: `--regex "<REGEX>"`
- Alias: `-r "<REGEX>"`

### Example 1:
List only the files starting with "ara" and ending with ".fbi" in the "/unitscb/" directory.
```sh
hpi list data.hpi --regex "^\/unitscb\/ara.*\.fbi$"
```
