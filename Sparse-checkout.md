If your Git is new enough to support sparse checkouts, you can avoid a lot of compilation time and workspace size by adding the following to `.git/info/sparse-checkout`:

    /*                                                                                                                      
    !/libs/*/                                                                                                               
    /libs/cairo/*                                                                                                           
    /libs/gmp/*                                                                                                             
    /libs/libpng/*                                                                                                          
    /libs/mpfr/*                                                                                                            
    /libs/pixman/*                                                                                                          
    /libs/zlib/*                                                                                                            
    !/utils/*/                                                                                                              
    !/texk/*/                                                                                                               
    /texk/kpathsea/*                                                                                                        
    /texk/texlive/*                                                                                                         
    /texk/web2c/*

Additionally, these lines are useful to avoid autotools-generated files in your workspace:

    !configure
    !Makefile.in
    !aclocal.m4

Of course, you'll need to run `./reautoconf` in your workspace to populate these files and have a buildable tree.