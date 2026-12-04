CROSS_COMPILE ?= aarch64-linux-gnu-

CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall -Wextra -fPIC

all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(CFLAGS) -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o hello

clean:
	rm -f hello libmessage.so main.o message.o

.PHONY: all clean
