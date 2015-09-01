Welcome to the chibi_test wiki!

### How to use with automake
**configure.ac**
```
AM_INIT_AUTOMAKE([subdir-objects])
...
AC_REQUIRE_AUX_FILE([tap-driver.sh])
```

**Makefile.am**
```
TESTS = test/alltests
...
LOG_DRIVER = env AM_TAP_AWK='$(AWK)' $(SHELL) \
              $(top_srcdir)/tap-driver.sh
...
check_PROGRAMS = $(TESTS)

test_alltests_SOURCES = test/mytest.c test/chibi.c
```