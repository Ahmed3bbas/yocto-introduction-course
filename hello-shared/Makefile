
CROSS_COMPILE_PREFIX := ""
CROSS_COMPILE := $(CROSS_COMPILE_PREFIC)gcc
CFLAGS := -I.
LDFLAGS := -L. -lmessage -Wl,-rpath,.
APP_NAME := hello

build_lib : message.c
	$(CROSS_COMPILE) -fPIC -shared message.c -o libmessage.so

install: main.c message.h libmessage.so
	$(CROSS_COMPILE) $(CFLAGS) main.c $(LDFLAGS) -o $(APP_NAME)

clean:
	rm -f *.o *.so $(APP_NAME)
