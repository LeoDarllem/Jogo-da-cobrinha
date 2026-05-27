# Jogo-da-cobrinha
Um joguinho como treinamento de linguagem em C

#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
#include <windows.h>
#include <time.h>

#define LARGURA 40
#define ALTURA 20
#define TAMANHO_MAX 100

int x[TAMANHO_MAX], y[TAMANHO_MAX];
int tamanho;
int frutaX, frutaY;
int direcao;
int pontuacao;

void esconderCursor() {
    HANDLE hConsole = GetStdHandle(STD_OUTPUT_HANDLE);
    CONSOLE_CURSOR_INFO cursorInfo;

    GetConsoleCursorInfo(hConsole, &cursorInfo);
    cursorInfo.bVisible = FALSE;
    SetConsoleCursorInfo(hConsole, &cursorInfo);
}

void moverCursor(int x, int y) {
    COORD coord;
    coord.X = x;
    coord.Y = y;
    SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), coord);
}

void gerarFruta() {
    frutaX = rand() % (LARGURA - 2) + 1;
    frutaY = rand() % (ALTURA - 2) + 1;
}

void iniciarJogo() {
    tamanho = 3;

    x[0] = LARGURA / 2;
    y[0] = ALTURA / 2;

    x[1] = x[0] - 1;
    y[1] = y[0];

    x[2] = x[1] - 1;
    y[2] = y[1];

    direcao = 77;
    pontuacao = 0;

    gerarFruta();
}

void desenhar() {
    moverCursor(0, 0);

    printf("Pontuacao: %d\n", pontuacao);

    for (int i = 0; i < ALTURA; i++) {
        for (int j = 0; j < LARGURA; j++) {

            if (i == 0 || i == ALTURA - 1 || j == 0 || j == LARGURA - 1) {
                printf("#");
            }
            else if (i == frutaY && j == frutaX) {
                printf("@");
            }
            else {
                int parte = 0;

                for (int k = 0; k < tamanho; k++) {
                    if (x[k] == j && y[k] == i) {
                        if (k == 0)
                            printf("O");
                        else
                            printf("o");

                        parte = 1;
                        break;
                    }
                }

                if (!parte)
                    printf(" ");
            }
        }

        printf("\n");
    }
}

void entrada() {
    if (_kbhit()) {
        int tecla = _getch();

        if (tecla == 224)
            direcao = _getch();
    }
}

void logica() {
    for (int i = tamanho; i > 0; i--) {
        x[i] = x[i - 1];
        y[i] = y[i - 1];
    }

    switch (direcao) {
        case 72:
            y[0]--;
            break;

        case 80:
            y[0]++;
            break;

        case 75:
            x[0]--;
            break;

        case 77:
            x[0]++;
            break;
    }

    if (x[0] <= 0 || x[0] >= LARGURA - 1 ||
        y[0] <= 0 || y[0] >= ALTURA - 1) {

        Sleep(500);
        iniciarJogo();
        return;
    }

    for (int i = 1; i < tamanho; i++) {
        if (x[0] == x[i] && y[0] == y[i]) {
            Sleep(500);
            iniciarJogo();
            return;
        }
    }

    if (x[0] == frutaX && y[0] == frutaY) {
        tamanho++;
        pontuacao += 10;
        gerarFruta();
    }
}

int main() {
    srand(time(NULL));

    esconderCursor();
    iniciarJogo();

    while (1) {
        desenhar();
        entrada();
        logica();

        Sleep(100);
    }

    return 0;
}
