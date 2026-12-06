
CCP ?= aarch64-linux-
CROSS_COMPILE := $(CCP)gcc
mylib := message
LDFLAGS := -L. -l$(mylib) -Wl,-rpath,.
APP_NAME := hello

all: build_lib build_app

build_lib : $(mylib).c
	$(CROSS_COMPILE) -fPIC -shared $(mylib).c -o libmessage.so

build_app: main.c $(mylib).h lib$(mylib).so
	$(CROSS_COMPILE) main.c $(LDFLAGS) -o $(APP_NAME)

clean:
	rm -f *.o *.so $(APP_NAME)
