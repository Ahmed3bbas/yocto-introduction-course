
CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc
mylib := message
LDFLAGS := -L. -l$(mylib) -Wl,-rpath,.
APP_NAME := hello

all: build_lib build_app

build_lib : $(mylib).c
	$(CC) -fPIC -shared $(mylib).c -o libmessage.so

build_app: main.c $(mylib).h lib$(mylib).so
	$(CC) main.c $(LDFLAGS) -o $(APP_NAME)

clean:
	rm -f *.o *.so $(APP_NAME)
