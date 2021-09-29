
To install E-VO on your system, just copy the whole distribution to some
place in your system, extend your path to the BIN directory, and assign
EMODULES:  to the `Modules' directory.  If you're upgrading from a previous
version, please reinstall this release which includes the latest OS 3.2
modules and compiler.

syntax of the compiler (2.04+):

OURCE/A,REG=NUMREGALLOC/N/K,LARGE/S,SYM=SYMBOLHUNK/S,NOWARN/S
QUIET/S,ASM/S,ERRLINE/S,ERRBYTE/S,SHOWBUF/S,ADDBUF/N/K,COMPILESTACK/N/K,
IC=IGNORECACHE/S,HOLD/S,WB/S,LINEDEBUG/S,OPTI/S,DEBUG/S,NILCHECK/S,
SHOWFNAME/S,DEFINE/M',0

for 1.2 to 2.03:

evo [-opts] <sourcefile>

As an example we'll compile the program 'HelloWorld.e'. The compiler will
produce an executable 'HelloWorld'.

1>  cd e:src
E:Src>  evo helloworld

E-VO E Compiler/Assembler/Linker/PP v3.4.0-rc1 (14.09.2021)
developing as "EC" '1991-97 by Wouter van Oortmerssen
developing as "GEC" '1999/2003 by grio
developing as "E-VO" '2021 by Darren Coles
lexical analysing ...
parsing and compiling ...
no errors
E:Src>  helloworld
Hello, World!
E:Src>  list
HelloWorld.e                  89 ----rwed Oggi      17:37:00
helloworld                   656 ----rwed Oggi      17:37:00
2 files - 4 blocks used
E:Src>

note: the compiler cannot be made resident

Options.
These are standard AmigaDos options. You can see them at any time by typing
'EVO ?'. For 1.2 options the old unix-like switches are used (need to be
written together, preceded by a "-"):

LARGE           -l      compiles with large code/data model (see @{" 16A " link CH_16A }, OPT LARGE).
ASM             -a      puts E-VO into assembler mode (see @{" 15D " link CH_15D }, OPT ASM).
NOWARN          -n      suppresses warnings (see @{" 16A " link CH_16A }, OPT NOWARN)
SYM             -s      adds a symbolhunk to the executable, for use with
                        profilers, debuggers, disassemblers etc.
LINEDEBUG       -L      adds a "LINE" debughunk to the executable, for use
                        with profilers, debuggers etc. (see @{" 17K " link CH_17K }).
REG=N           -rN     uses N regs per PROC for register-allocation.
                        (default is 0 for the time being, read elsewhere
                        about how to use this!)
QUIET           -q      if there are no errors or warnings, E-VO won't output
                        anything.
WB              -w      puts wb to front (for scripts)
SHOWBUF         -b      shows buffer memory usage information
ADDBUF=X        -mX     forces E-VO to allocate more memory for its buffers.
                        X ranges 1..9, the minimum number of 100k blocks to allocate.
                        default is 1 (never needed).
COMPILESTACK            Allows you to override the size of the compilestack in case you
                        get workspace full errors.
ERRLINE         -e      give the line# the error was on as returnvalue
ERRBYTE         -E      give the byte-offset in the file the error was on
                        as returnvalue
IGNORECACHE     -c      don't use the module-cache in any way
HOLD            -h      wait for a <return> on the commandline before
                        exiting E-VO.
OPTI                    enable all optimisations (currently equals REG=5 and STRMERGE on)
DEBUG                   attach debug infos to executable/module (see @{" 17K " link CH_17K })
NILCHECK                insert code at every "." or "[]" dereference to check
                        for a NIL pointer. Will throw an exception of the form
                        Throw("NIL",source_line_number)
SHOWFNAME               Displays the filename of the E file being compiled.
DEFINE                  Equivalent to #DEFINE in your code, defines a macro

example:  evo large blabla
compiles blabla.e with large model.
NOTE: in most cases you won't need to use any of these options

