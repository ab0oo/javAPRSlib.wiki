Development Environment
====

Tips for setting up your development environment for javAPRSlib

Test-Driven Development
-----

For those who prefer a minimalist environment without an IDE, a file watcher is included
in the Maven configuration which will recompile the library and run all unit tests anytime
a file is saved in your editor. Just keep a terminal window open on the side with this
command:

    mvn fizzed-watcher:run

Then on every save, it will re-run all the unit tests.
