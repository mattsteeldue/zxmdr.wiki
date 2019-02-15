# mdr.pl
![](https://upload.wikimedia.org/wikipedia/commons/6/66/ZX_Spectrum_and_Microdrive.jpg)
  This is a script that allows you to manipulate .MDR cartrige files.
  This script needs a .MDR filename that is read entirely at start.
  Then some operations will be performed based on options given.
  
  Usage is:
  
    perl mdr.pl [switch] <cartridge> [list] [key=value ...]
    
  where [switch] can be
  
     -h    for help
     -l    show catalog
     -f    used with -l switch: Show free sectors.
     -b    used with -l switch: Show bad sectors.
     -s    with -l show sectors used instead of file details
     -r    removes autorun LINE from programs in cartridge.
     -g    get a [list] of filename to a host file
     -p    put a [list] of filename from a host file
     -v    verbose, show much details at start

  <cartridge> is the filename of a .MDR file.
  Normally operation will be done "in-place" unless an out option is specified.

  [key=value] available are
    
    out=output.mdr  create a new cartridge file, original is unchanged.
    rename=name     rename "name" inside .MDR new name is "to" option
    copy=name       copy "name". New name specified with "to" option
    to=newname      destination "name" in .MDR (used with rename, copy, get, put).
    erase=name      erase "name" from .MDR
    label=name      change label of cartridge.
    
    get=name        gets a file from .MDR and write it to host file
    dump=name       same as get, but output is just a dump file
    host=file.out   host file involved in get/put operation
    put=name        reads host files and create files (put) to .MDR
    
    noautorun=name  remove autorun of a single file "name" inside .MDR
    autorun=name    set autorun of a single file "name" inside .MDR
    line=number     used with autorun option to specify run

  Examples.

    -l xyz.mdr noautorun=run                     remove autorun from "run"
    -l xyz.mdr erase=run                         erase "run" file
    -l xyz.mdr rename=abc to=ABC                 rename "abc" to "ABC"
    -l xyz.mdr -p tape=afile.tap                 put afile.tap content  
    -l xyz.mdr put=[f1,f2] to=file1              put files
    