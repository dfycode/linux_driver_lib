CC = aarch64-linux-gnu-gcc

TARGET = test_app
SRCS = test_app.c
OBJS = $(SRCS:.c=.o)

OUTPUT_DIR := ./../../build

$(TARGET): $(OBJS)
	$(CC) $(OBJS) -o $(TARGET)

	mv -f $(TARGET) $(OUTPUT_DIR)
%.o: %.c
	$(CC) -c $< -o $@
	
clean:
	rm -f $(OBJS) $(TARGET)

.PHONY: clean
