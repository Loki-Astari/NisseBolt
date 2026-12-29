CONFIG_NAME					= NisseBolt
THORSANVIL_ROOT				?= $(realpath ../../)
COVERAGE_REQUIRED			= 30
TARGET						= ThorsSlack.head

# The unit tests are template heavy and use a lot of memory to compile.
# Limit the number of parallel compiles so the CI machines do not run out of memory.
# Override with: make JOBS=8
JOBS						?= 2


CXXFLAGS					+= -DDISABLE_SLACKTEST=$(DISABLE_SLACKTEST)
FILE_WARNING_FLAGS			+= -Wno-missing-braces -Wno-deprecated-copy-with-user-provided-dtor -Wno-deprecated-declarations
LDLIBS_EXTERN_BUILD			+= ThorSerialize MagicEnum Nisse event


UNITTEST_CXXFLAGS			+= -O2
UNITTEST_LDLIBS				+= $(EVENT_THREADS_LIB)
UNITTEST_LDLIBS_HEADERONLY	+= -lcrypto -lssl


include $(THORSANVIL_ROOT)/build/tools/Makefile
