#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

// ======== ESTRUTURAS ========

typedef struct {
    char nome[50];
    int forcaMaldita;
    int tecnicaAmaldicoada;
    int dominioExpandido;
    int energiaCE;
    int velocidade;
} Carta;

// ======== BARALHO DE CARTAS ========

Carta cartas[] = {
    {"Yuji Itadori", 60, 80, 65, 55, 75},
    {"Megumi Fushiguro", 73, 70, 68, 62, 60},
    {"Nobara Kugisaki", 70, 72, 74, 66, 72},
    {"Satoru Gojo", 95, 85, 90, 92, 80},
    {"Sukuna", 94, 88, 86, 93, 74},
    {"Maki Zenin", 67, 82, 78, 80, 70},
    {"Panda", 75, 76, 72, 74, 80},
    {"Aoi Todo", 78, 73, 77, 79, 84},
    {"Kento Nanami", 77, 75, 71, 81, 80},
    {"Mahito", 76, 87, 83, 85, 75},
    {"Toge Inumaki", 69, 71, 67, 63, 73},
    {"Yuta Okkotsu", 89, 84, 88, 90, 82},
    {"Kenjaku", 86, 89, 85, 87, 78},
    {"Yuki Tsukumo", 88, 83, 89, 84, 86},
    {"Choso", 79, 77, 75, 76, 71},
    {"Haruta Shigemo", 65, 68, 64, 60, 69},
    {"Mai Zenin", 63, 66, 62, 61, 67},
    {"Naobito Zenin", 82, 79, 81, 83, 77},
    {"Kinji Hakari", 74, 78, 73, 72, 81},
    {"Hajime Kashimo", 85, 86, 84, 88, 89}
};

int total_cartas = sizeof(cartas) / sizeof(cartas[0]);

// ======== FUNÇÕES ========

Carta escolher_carta() {
    int indice = rand() % total_cartas;
    return cartas[indice];
}

void mostrar_carta(Carta c) {
    printf("\n--- %s ---\n", c.nome);
    printf("1. Força Maldita: %d\n", c.forcaMaldita);
    printf("2. Técnica Amaldiçoada: %d\n", c.tecnicaAmaldicoada);
    printf("3. Domínio Expandido: %d\n", c.dominioExpandido);
    printf("4. Energia CE: %d\n", c.energiaCE);
    printf("5. Velocidade: %d\n", c.velocidade);
}

int comparar_atributo(Carta jogador, Carta computador, int atributo) {
    int valorJogador, valorComputador;

    switch (atributo) {
        case 1:
            valorJogador = jogador.forcaMaldita;
            valorComputador = computador.forcaMaldita;
            break;
        case 2:
            valorJogador = jogador.tecnicaAmaldicoada;
            valorComputador = computador.tecnicaAmaldicoada;
            break;
        case 3:
            valorJogador = jogador.dominioExpandido;
            valorComputador = computador.dominioExpandido;
            break;
        case 4:
            valorJogador = jogador.energiaCE;
            valorComputador = computador.energiaCE;
            break;
        case 5:
            valorJogador = jogador.velocidade;
            valorComputador = computador.velocidade;
            break;
        default:
            printf("Atributo inválido!\n");
            return 0;
    }

    printf("\nAtributo escolhido: %d\n", atributo);
    printf("%s: %d  vs  %s: %d\n", jogador.nome, valorJogador, computador.nome, valorComputador);

    if (valorJogador > valorComputador) {
        printf("\n🎉 Você venceu esta rodada!\n");
        return 1;
    } else if (valorJogador < valorComputador) {
        printf("\n💀 O computador venceu esta rodada!\n");
        return -1;
    } else {
        printf("\n⚖️ Empate!\n");
        return 0;
    }
}

int jogar_rodada() {
    printf("\n===== NOVA RODADA =====\n");
    Carta jogador = escolher_carta();
    Carta computador = escolher_carta();

    printf("\nSua carta:");
    mostrar_carta(jogador);

    int escolha;
    printf("\nEscolha um atributo para competir (1-5): ");
    scanf("%d", &escolha);

    printf("\nCarta do COMPUTADOR:");
    mostrar_carta(computador);

    return comparar_atributo(jogador, computador, escolha);
}

// ======== LOOP PRINCIPAL ========

void jogar() {
    int pontosJogador = 0;
    int pontosComputador = 0;
    char continuar;

    do {
        int resultado = jogar_rodada();

        if (resultado == 1) pontosJogador++;
        else if (resultado == -1) pontosComputador++;

        printf("\nPlacar: Você %d x %d Computador\n", pontosJogador, pontosComputador);

        printf("\nDeseja jogar outra rodada? (s/n): ");
        scanf(" %c", &continuar);

    } while (continuar == 's' || continuar == 'S');

    printf("\n===== FIM DE JOGO =====\n");
    if (pontosJogador > pontosComputador)
        printf("🏆 Você é o vencedor final!\n");
    else if (pontosJogador < pontosComputador)
        printf("💀 O computador venceu no total!\n");
    else
        printf("⚖️ O jogo terminou empatado!\n");
}

// ======== MAIN ========

int main() {
    srand(time(NULL));
    jogar();
    return 0;
}
