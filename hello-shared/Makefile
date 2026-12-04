CROSS_COMPILE ?= aarch64-linux-gnu-
CC := $(CROSS_COMPILE)gcc

.PHONY: all clean

all: hello libmessage.so

message.o: message.c message.h
	$(CC) -fPIC -c $< -o $@

libmessage.so: message.o
	$(CC) -shared $< -o $@

main.o: main.c message.h
	$(CC) -c $< -o $@

hello: main.o libmessage.so
	$(CC) $< -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o $@

clean:
	rm -f message.o libmessage.so main.o hello
