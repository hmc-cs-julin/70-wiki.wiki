Manually running the compiler and linker at the command-line gets quite tedious. It’s also quite easy to make mistakes (i.e., recompile and not relink, or vice versa, or recompile the wrong parts). Fortunately, we can use a tool called `make` to automate much of this work.

To tell make what to do, we create a configuration file named Makefile. A Makefile lets you specify rules of the form "if any of these ‹dependencies› change, then ‹target› needs to be updated by running one or more ‹commands›." For example, here is a Makefile that will compile Homework 3's code:

```makefile
our-movie: our-movie.o movie.o sprite.o
         clang++ -o our-movie our-movie.o movie.o sprite.o -lncurses
movie.o: movie.cc movie.h
         clang++ -c -g -std=c++11 -pedantic -Wall -Wextra movie.cc
sprite.o: sprite.cc sprite.h
         clang++ -c -g -std=c++11 -pedantic -Wall -Wextra sprite.cc
our-movie.o: our-movie.cc
         clang++ -c -g -std=c++11 -pedantic -Wall -Wextra our-movie.cc
```

Each section of the Makefile has the form

```makefile
‹target› : ‹dependences›
    ‹commands›
```

Specifically, the example Makefile above tells us that:

1. If any of `our-movie.o`, `movie.o`, or `sprite.o` change, then `our-movie` needs to be recreated, using the linking command `clang++ -o our-movie ....`

2. If `movie.cc` or `movie.h` change, then `movie.o` needs to be updated, using the command `clang++ -c ... movie.cc`

3. If `sprite.cc` or `sprite.h` change, then `sprite.o` needs to be updated, using the command `clang++ -c ... sprite.cc`

4. If `our-movie.cc` changes, then `our-movie.o` needs to be updated, using the command `clang++ -c ... our-movie.cc`


We can then say `make sprite.o` to get an up-to-date `sprite.o`. More usefully, we can say `make our-movie` to ensure that the `our-movie` program is completely up-to-date. Even better: if you just say `make`, it picks the first `‹target›` in your Makefile. Here, then, saying `make` is the same as saying `make our-movie`. Because of that, it's idiomatic to always order a Makefile so that the most useful item is placed first; then you can recompile just by saying `make`!

`make` is smart in two ways:

1. It can detect when some or all of your program has not changed, and skips those commands.  The way it does this isn't totally foolproof - most implementations base this on timestamps.  At times, simply running `make` may not be sufficient - you'll have to use a command like `make clean; make` (described below).

2. It operates recursively. If we say `make shuffle`, `make` checks that everything `shuffle` depends on is up-to-date before deciding whether to re-link. So, if you edit `random.cc` and say `make shuffle`, `make` figures out that `random.o` is out of date and recompiles it, and then sees that `random.o` has changed and hence re-links `shuffle`.

There are a couple of tricks to getting your Makefile working:
* It's impossible to see in the example, but every `‹command›` line in the `Makefile` must start with a literal "tab" character! If you try to use 8 space characters instead of one tab character, your Makefile will not work at all. Thus, Makefiles are exempt from the usual CS 70 rule that you should indent using spaces rather than tab characters.  Additionally, **no** lines should start with a tab character **except** for the `‹command›` lines.
* Of course, you also need to get the dependencies right. In general, a `.o` file will depend on the corresponding `.cc` file and any user-written header files that `.cc` file includes. Similarly, a runnable program like `shuffle` will depend on the `.o` files to be linked.

## Phony Targets

In addition to the names of files or programs that we want to keep up-to-date, we can define "phony" targets in our Makefiles. It is idiomatic to include the following "phony" targets:
* `clean`, which gets rid of all generated files (e.g. `.o` files and compiled executables)
* `all`, which has all relevant programs as dependencies, but runs no commands. Having this target ensures all its dependencies are up to date (as usual), but then doesn't do anything else. It is idiomatic for `all` to be the *first* target in a Makefile, so that `make` will bring all executables up to date. 

We can add these phony targets to the Makefile above:

```makefile
all: our-movie
clean: 
         rm *.o our-movie
our-movie: our-movie.o movie.o sprite.o
         clang++ -o our-movie our-movie.o movie.o sprite.o -lncurses
movie.o: movie.cc movie.h
         clang++ -c -g -std=c++11 -pedantic -Wall -Wextra movie.cc
sprite.o: sprite.cc sprite.h
         clang++ -c -g -std=c++11 -pedantic -Wall -Wextra sprite.cc
our-movie.o: our-movie.cc
         clang++ -c -g -std=c++11 -pedantic -Wall -Wextra our-movie.cc
```

Another useful phony target is `again`, which just cleans and then re-makes everything.

```makefile
again: clean all
```

## Eliminating Redundancy

One problem with the `Makefile` above is its redundancy. If we wanted to use the `g++` compiler instead of `clang++`, or if we wanted to turn on even more compiler warnings, we’d have to make lots of changes in lots of places, which is tedious and error-prone.

We can reduce that redundancy by using variables in the makefile. Specifically, if we have the line

```makefile
VARIABLE = some text
```

in the Makefile, then any appearance of the phrase `$(VARIABLE)` is automatically replaced by `some text`.

By convention, `CXX` is the variable name for the C++ compiler, while `CXXFLAGS` is the name for the flags passed to the compiler.  Last, but not least, `CPPFLAGS` is the name traditionally given to flags passed to the C pre-processor.

We can update our Makefile from above to include variables:

```makefile
CXXFLAGS = -g -std=c++11 -Wall -Wextra 
CXX = clang++

TARGETS = our-movie
OUR_MOVIE_OBJECTS = our-movie.o movie.o sprite.o

all: $(TARGETS)
clean: 
         rm *.o $(TARGETS)
our-movie: $(OUR_MOVIE_OBJECTS)
         $(CXX) -o our-movie $(OUR_MOVIE_OBJECTS) -lncurses
movie.o: movie.cc movie.h
         $(CXX) -c $(CXXFLAGS) movie.cc
sprite.o: sprite.cc sprite.h
         $(CXX) -c $(CXXFLAGS) sprite.cc
our-movie.o: our-movie.cc
         $(CXX) -c $(CXXFLAGS) our-movie.cc
```

#### Important!
If you update the variables (for example the compiler, or the flags) and then run `make` again, it won't recompile or link - you'll have to clean and make it over again.

At this point, you should know everything you need to know about Makefiles to succeed in CS 70.  Below are some more advanced hints and tips to make smarter Makefiles.

## Automatic variables

There are some special variables you can use in Makefiles called automatic variables - essentially, they are variables that are automatically defined by the `make` runtime.

`$@` is the filename of the target of the rule.  For example,

```makefile
target: dependencies
    do_something -o $@
```

`$<` is the name of the first dependency.

``` makefile
executable: test.o
    $(CXX) -o executable $<
```

`$^` is the names of all the prerequisites, with spaces between them.

```makefile
executable: test1.o test2.o test3.o
    $(CXX) -o executable $^
```

There are [many more of these](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html) but these are the most likely to be used or seen.

## The truth about variable assignment

There are two flavors of variables in `make` - recursively expanding, and simply expanding.

```makefile
SIMPLE := some_value
RECURSIVE = some_other_value
```

Here, `$(SIMPLE)` is a simply-expanded variable.  It will take whatever values are on the right-hand side of the assignment, expand them if necessary, and then set `$(SIMPLE)` equal to that value **when it is defined**.  `$(RECURSIVE)` is a recursively-expanded variable.  It does the same thing, except it performs the expansion whenever the variable is actually used, using the values at that time.  For example, consider this slightly more complex example:

```makefile
VARIABLE = Hello, world
SIMPLE := $(VARIABLE)
RECURSIVE = $(VARIABLE)
VARIABLE = Goodbye
```

In this case, `$(SIMPLE)` will be defined as the value of `$(VARIABLE)` when it was defined - in this case, `Hello, world`.  `$(RECURSIVE)` isn't as simple - when it is first defined, it just knows that it is equal to `$(VARIABLE)`.  When `$(VARIABLE)` changes, `$(RECURSIVE)` will reflect that.

There are two additional methods of assigning to a variable - if-absent assignment, and incremental assignment.

```makefile
ABSENT ?= default_value
VARIABLE += more_stuff
```

Using `?=` will assign to `ABSENT` iff it does not yet exist, while `+=` appends to a variable - if that variable does not yet exist, it will create it and set it equal to the given value.

You can also create empty values

```makefile
EMPTY = 
```

This can be nice if you know that you may want to use some flags later, but you don't have any you need to set at the moment.  Then you can just do

```makefile
target: dependencies
        command $(EMPTY)
```

Then if we need to add flags later, we just edit the variable declaration and all of the commands will be updated.

## Conditionals

You can do normal control flow with Makefiles as well.  For example, if-else can be done in this way

```makefile
CLANG := $(shell clang++ --version)
MINGW := $(shell mingw32-g++ --version)

ifdef CLANG
    CXX = clang++
else 
    ifdef MINGW
        CXX = mingw32-g++
    else
        CXX = g++
    endif
endif
```

All that is happening is if `$(CLANG)` is defined, it sets the compiler to `clang++`, otherwise, it tries to use the `mingw32-g++` compiler, otherwise it falls back to `g++`.  The part above that is a bit trickier, and is discussed below.

You can also do loops.  A for loop would look like this:

```makefile
for var_name in space separated values to iterate over ; do \
        command $$var_name ; \
done
```

For example, 

```makefile
for number in 1 2 3 4 ; do \
        ./a.out $$number ; \
done
```

Supposing that `./a.out` takes a single integer as a command line argument and then prints it to stdout, this would print out
```
1
2
3
4
```

While loops are a thing too

```makefile
number=1 ; while [[ $$number -le 10 ]] ; do \
        echo $$number ; \
        ((number = number + 1)) ; \
done
```

## Builtin `make` functions

The `$(shell)` thing from above is a builtin function that `make` has - it allows you to execute arbitrary shell commands.  In the example above, those variables are only defined if the commands succeed (which they won't if the compiler doesn't exist on that machine).

There are other useful functions as well, such as `$(info)`.  It can be used to print out variables and their values to stdout.  For example,

```makefile
$(info Using the [${CXX}] compiler with [${CXXFLAGS}] flags)
```

Use the `[${var_name}]` syntax to print out variable values.

## Recursive Makefiles

Sometimes there can be too many things in a single Makefile to be readable - assuming you have some sane directory structure, where things are organized based on their directory, and things within a directory are only dependent on things in that directory or below, you can have a Makefile in every directory that is responsible for handling its own directory, and triggering all sub-directories.  This could look something like this (assuming all of the stuff for the current directory is in there as well).

```makefile
.PHONY: sub_directory_stuff

sub_directory_stuff:
    $(MAKE) -C sub_directory
```

For learning far more about 'make' than you ever wanted to, read up on [the manual here](https://www.gnu.org/software/make/manual/html_node/) or from the man page on the command line.