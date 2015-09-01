## Welcome to the chibi_test wiki!

### How to use with automake

chibi_test provides a simple test runner that supports the TAP protocol. If you are using automake, using this runner can help providing more details about your tests.

For more information about the TAP protocol: [automake: Using the TAP test protocol](https://www.gnu.org/software/automake/manual/html_node/Using-the-TAP-test-protocol.html#Using-the-TAP-test-protocol)

Below are some examples how to set up the respective project files to support TAP protocol tests.

**mytest.c**
```C
#include "chibi.h"

...
int main(int argc, char **argv)
{
  chibi_suite *suite = chibi_suite_new();
  chibi_summary_data summary;
  chibi_suite_add_test(suite, MyTest1);
  chibi_suite_add_test(suite, MyTest2);
  ...
  chibi_suite_run_tap(suite);
  chibi_suite_summary_data(suite, &summary);
  chibi_suite_delete(suite);
  return summary.num_failures;
}
```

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