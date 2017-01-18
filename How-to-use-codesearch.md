# How to use codesearch

Copied from https://swtch.com/~rsc/regexp/regexp4.html

## index

The first step is to run cindex with a list of directories or files to include in the index:

    cindex /usr/include $HOME/src

By default cindex adds to the existing index, if one exists, so the last command is equivalent to the pair of commands:

    cindex /usr/include
    cindex $HOME/src

With no arguments, cindex refreshes an existing index, so after running the previous commands,

    cindex

will rescan `/usr/include` and `$HOME/src` and rewrite the index. Run `cindex -help` for more details.

