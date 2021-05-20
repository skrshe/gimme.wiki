# Gimme
gm - a git multitool

# Usage
    gm <flags> <command> <flags> <pattern> <destination>

# Flags
-c --color=<when>

    turn on color output, defaults never

    opts: auto,always,never

-C --configdir <configdir>

    specifies a different configuration direcory for current issue of gm

-l --list-details

    Use a long listing format with file metadata

-v --version

    show version

-V --verbose

    make gm be the bitch you want it to be

# Commands
## editing
spawn <repo>

    spawn repo at domain. this is done by default

        -w --spawn-wiki

            spawn wiki for given repo. this is done by default if repo ends with .wiki

        -t --template user/repo

            use other repos as a template for this one

        -l --license <license>

            generate license at new repo

        -L --license-in-readme

            append simplified license to end of readme file

modify <repo>

    change a repo settings

        -p --public <bool>

config <domain>

    git config as well as domain account config

graph

    spark

        sparkline in terminal

    log

        magit style git commit history viewer.

        -D --direction <direction>

            direction of changes default down

            opts: up,down

    tree

        tree of repo directory

    -h --hash

        show file and branch hash.

    -H --history-count

        how many history items to show. default 7.

    -c --laest-contributer

        show latest contributer name to the right

    -d --dated <%H%M%S>

        show date to the far right. optionaly supply date format using linux `date` command syntax


alias <command> <alias>

    alias an often used <command> which could have multiple options or be a convoluted pipe, to `gm <alias>`

toilet

    git porcelain

    -s --server

        serve git details to an external program

# valid input
```
https://domain.com/user/repo
domain.com/user/repo
user/repo
repo.wiki
domain.com/regex
```

# Functionality
- use sensible defaults
- dont cause a mess

# Examples
gm regex
    1. searches list of defined domains for a match of the input with either user or repo
    2. returns a list and prompts user to select one
    3. if in a git repo output a list branches
gm user/repo
    1. searches list of defined domains  and if not found asks the user to supply a domain
    2. if it gets back more than one domain for specified user/repo it prompts the user to
    select one
    3. if localdir is supplied it clones the specied remote to localdir
gm git@srcht.com:User/repo localdir
    get straight down to busieness
gm user/repo/dir/subdir/file.txt
    fetch a stand alone file or folder from a git repository
gm download repo
    fetch and unpack latest release of repo
gm repo.wiki
    clone/create and clone repo wiki depending on permissions

# Safety
- if user requests a repo that is really similar to an existing repo in there
database prompt user to confirm spawning of the new repo or cloning of the
original

# See also
git(1)
