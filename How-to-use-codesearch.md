# How to use codesearch

Copied from https://swtch.com/~rsc/regexp/regexp4.html

## Index

The first step is to run cindex with a list of directories or files to include in the index:

    cindex /usr/include $HOME/src

By default cindex adds to the existing index, if one exists, so the last command is equivalent to the pair of commands:

    cindex /usr/include
    cindex $HOME/src

With no arguments, cindex refreshes an existing index, so after running the previous commands,

    cindex

will rescan `/usr/include` and `$HOME/src` and rewrite the index. Run `cindex -help` for more details.

The index file contains a list of paths (for reindexing, as described above), a list of indexed files, and then the same posting lists we saw at the beginning of this article, one for each trigram. In practice, this index tends to be around 20% of the size of the files being indexed. For example, indexing the Linux 3.1.3 kernel sources, a total of 420 MB, creates a 77 MB index. Of course, the index is organized so that only a small fraction needs to be read for any particular search.

## Search 

Once the index has been written, run csearch to search:

    csearch [-c] [-f fileregexp] [-h] [-i] [-l] [-n] regexp

The regexp syntax is RE2's, which is to say [basically Perl's, but without backreferences](http://code.google.com/p/re2/wiki/Syntax). 

```
cindex -h
usage: cindex [options] [path...]

Options:

  -verbose     print extra information
  -list        list indexed paths and exit
  -reset       discard existing index
  -indexpath FILE
               use specified FILE as the index path. Overrides $CSEARCHINDEX.
  -cpuprofile FILE
               write CPU profile to FILE
  -logskip     print why a file was skipped from indexing
  -no-follow-symlinks
               do not follow symlinked files and directories
  -maxFileLen BYTES
               skip indexing a file if longer than this size in bytes (Default: 1073741824)
  -maxlinelen BYTES
               skip indexing a file if it has a line longer than this size in bytes (Default: 2000)
  -maxtrigrams COUNT
               skip indexing a file if it has more than this number of trigrams (Default: 30000)
  -maxinvalidutf8ratio RATIO
               skip indexing a file if it has more than this ratio of invalid UTF-8 sequences (Default: 0.1)
  -exclude FILE
               path to file containing a list of file patterns to exclude from indexing
  -filelist FILE
               path to file containing a list of file paths to index

cindex prepares the trigram index for use by csearch.  The index is the
file named by $CSEARCHINDEX, or else $HOME/.csearchindex.

The simplest invocation is

        cindex path...

which adds the file or directory tree named by each path to the index.
For example:

        cindex $HOME/src /usr/include

or, equivalently:

        cindex $HOME/src
        cindex /usr/include

If cindex is invoked with no paths, it reindexes the paths that have
already been added, in case the files have changed.  Thus, 'cindex' by
itself is a useful command to run in a nightly cron job.

By default cindex adds the named paths to the index but preserves
information about other paths that might already be indexed
(the ones printed by cindex -list).  The -reset flag causes cindex to
delete the existing index before indexing the new paths.
With no path arguments, cindex -reset removes the index.
```
