All colors on the prompt are customizable. If colors for a section is not defined, the default one is used.

**[Jump to examples](#examples)**

## How to configure colors

Colors are configured through a single environment variable named `TYPEWRITTEN_COLORS`.

Color for a section is configured with key, being the section, and value being the color value. The two are separated by a colon (`:`).

For multiple custom colors, separate the key-values with semicolons (`;`).

A simple example would be:
```bash
# symbol -> red
# current_directory -> yellow
export TYPEWRITTEN_COLORS="symbol:red;current_directory:yellow"
```

### Supported colors

Supported color values are either one of the 8 named colors (the displayed color will follow your terminal color scheme):

- default (foreground color)
- black
- red
- green
- yellow
- blue
- magenta
- cyan
- white

## Sections and their default value

| Section               | Description                                                                                          | Default value |
| --------------------- | ---------------------------------------------------------------------------------------------------- | ------------- |
| `prompt`              | The input of the command line (what you write).                                                      | `default`     |
| `symbol`              | The prompt symbol.                                                                                   | `blue`        |
| `symbol_error`        | The prompt symbol when an error return code is detected.                                             | `red`         |
| `error_code`          | The displayed error return code.                                                                     | `red`         |
| `git_branch`          | The current git branch.                                                                              | `magenta`     |
| `current_directory`   | The current directory and/or git home                                                                | `magenta`     |
| `arrow`               | The arrow between the current directory and the git branch (`->`).                                   | `default`     |
| `right_prompt_prefix` | When a right prompt prefix is set, it can be colored.                                                | `default`     |
| `host`                | The current host on `multiline` or `singleline_verbose` layouts.                                     | `yellow`      |
| `host_user_connector` | The `@` between host and user on `multiline` or `singleline_verbose` layouts.                        | `default`     |
| `user`                | The user between on `multiline` or `singleline_verbose` layouts.                                     | `yellow`      |
| `virtualenv`          | The current python virtual environment.                                                              | `default`     |
| `git_rebasing`        | The word `rebasing` replaces the git status when the current git repository in is currently rebasing | `magenta`     |
| `git_status_staged`   | The displayed `+` symbol coming from git status.                                                     | `green`       |
| `git_status_new`      | The displayed `?` symbol coming from git status.                                                     | `blue`        |
| `git_status_modified` | The displayed `!` symbol coming from git status.                                                     | `yellow`      |
| `git_status_renamed`  | The displayed `»` symbol coming from git status.                                                     | `cyan`        |
| `git_status_deleted`  | The displayed `—` symbol coming from git status.                                                     | `red`         |
| `git_status_unmerged` | The displayed `#` symbol coming from git status. (merge conflicts)                                   | `default`     |
| `git_status_diverged` | The displayed `~` symbol coming from git status. (branch has diverged from origin)                   | `blue`        |
| `git_status_ahead`    | The displayed `\|•` symbol coming from git status. (branch is ahead of origin)                       | `blue`        |
| `git_status_behind`   | The displayed `•\|` symbol coming from git status. (branch is behind of origin)                      | `blue`        |
| `git_status_stash`    | The displayed `$` symbol coming from git status.                                                     | `yellow`      |

## Examples

Here are some examples of configuring colors (and more) for the prompt:

### Example #1
```bash
export TYPEWRITTEN_SYMBOL="#"
export TYPEWRITTEN_COLORS="symbol:red;current_directory:red;arrow:black;git_branch:red;prompt:black"
```
![example #1](https://github.com/reobin/typewritten/raw/master/media/configuration_examples/bash.png)

### Example #2
```bash
export TYPEWRITTEN_PROMPT_LAYOUT="pure"
export TYPEWRITTEN_COLORS="current_directory:blue;arrow:yellow;git_branch:blue;symbol:yellow"
```
![example #2](https://github.com/reobin/typewritten/blob/master/media/configuration_examples/pure.png)

### Example #3 (wrong format)
```bash
export TYPEWRITTEN_PROMPT_LAYOUT="half_pure"
export TYPEWRITTEN_COLORS=";wrong_format:" # default values will be used
```
![example #3](https://github.com/reobin/typewritten/blob/master/media/configuration_examples/half_pure.png)