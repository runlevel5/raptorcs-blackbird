all: lpc devmem-aspeed

lpc: lpc.c
	$(CC) -o $@ $^

devmem-aspeed: devmem-aspeed.c
	$(CC) -o $@ $^

clean: rm -rf *.[od] lpc devmem-aspeed
