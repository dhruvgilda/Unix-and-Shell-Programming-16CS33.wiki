Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
DESCRIPTION
List information about the FILEs (the current directory by default). Sort entries alphabetically if none of -cftuvSUX nor --sort.
Mandatory arguments to long options are mandatory for short options too.
Options -
-s: with -l, print size of each file, in blocks.
-S: sort by file size
    --sort=WORD
 	extension -X, none -U, size -S, time -t, version -v, status -c, time -t, atime -u, access -u, use -u.
    --time=WORD
 	with -l, show time as WORD instead of modification time: atime, access, use, ctime or status; use specified time 
        as sort key if --sort=time.
    --time-style=STYLE
 	with -l, show times using style STYLE: full-iso, long-iso, iso, locale, +FORMAT. FORMAT is interpreted like 
        ‘date’; if FORMAT is FORMAT1<newline>FORMAT2, FORMAT1 applies to non-recent files and FORMAT2 to recent files; if 
        STYLE is prefixed with ‘posix-’, STYLE takes effect only outside the POSIX locale.
-t: sort by modification time.
-T: tab columns assume tab stops at each COLS instead of 8.
-u: with -lt: sort by, and show, access time with -l: show access time and sort by name otherwise: sort by access time.
