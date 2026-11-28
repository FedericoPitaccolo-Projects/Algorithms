# dal carattere '#' fino a fine riga, il testo dentro il Makefile e`
# un commento
# flags per la compilazione
CFLAGS = -Wall -g
# target ovvero nome dell'eseguibile che si intende produrre
TARGET1 = build/main_ex2
TARGET2 = build/test_main_ex2
# object files necessari per produrre l'eseguibile
OBJ1    = src/skip_list.o src/main_ex2.o
OBJ2    = src/skip_list.o src/test_main_ex2.o

# crea la cartella build/ se non esiste
build:
	mkdir build

$(TARGET1): build $(OBJ1)
	$(CC) $(OBJ1) $(LDFLAGS) -o $(TARGET1)
$(TARGET2): build $(OBJ2)
	$(CC) $(OBJ2) $(LDFLAGS) -o $(TARGET2)

# solitamente il target "all" e` presente. con questa funzionalità compilo tutto
all: $(TARGET1) $(TARGET2)

# regola esplicita per compilare i .c in src/ in .o nella stessa cartella
src/%.o: src/%.c
	$(CC) $(CFLAGS) -c $< -o $@

.PHONY: all build clean
clean:
	del /Q src\*.o build\*.exe 2>NUL || true