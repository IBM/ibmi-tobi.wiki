# Frequently Asked Questions

## I just extracted my source from source control and I am pointing to a library with object that are already built.  I only want to rebuild objects from source that I change after the extract?
* Bob is based on gmake so it is timestamp-driven.  The simplest solution is to simply touch all of the files just extracted so that they are older than the objects they will compile into.  Then only files that are edited will trigger builds.
```
find DIRECTORY -exec touch -d "2 days ago" {} +
```
Where DIRECTORY is the IFS directory containing your source.
If you know the oldest object, which you can find via 'ls -lt /QSYS.LIB/MYLIB.LIB' etc.
You could then do:
```
find DIRECTORY -exec touch -d "$(date -R -r /QSYS.LIB/MYLIB.LIB/OLDESTOBJ.PGM)" {} +
```