include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {

    char nome[50];
    int vida = 10;
    int nivel = 1;
    int moedas = 0;
    int xp = 0;
    int escolha;
    int recompensa;

    srand(time(NULL));

    printf("Digite o nome do personagem: ");
    scanf("%49s", nome);

    do {

        printf("\n===== MENU =====\n");
        printf("1 - Consultar personagem\n");
        printf("2 - Recuperar vida\n");
        printf("3 - Encontrar moedas\n");
        printf("4 - Enfrentar monstro\n");
        printf("5 - Sair\n");

        printf("\nEscolha: ");
        scanf("%d", &escolha);

        switch(escolha) {

            case 1:

                printf("\n===== PERSONAGEM =====\n");
                printf("Nome: %s\n", nome);
                printf("Vida: %d/100\n", vida);
                printf("Nivel: %d\n", nivel);
                printf("Moedas: %d\n", moedas);
                printf("XP: %d/100\n", xp);

                break;

            case 2:

                if(vida == 100) {
                    printf("\nSua vida ja esta cheia!\n");
                } else {

                    vida = vida + 20;

                    if(vida > 100) {
                        vida = 100;
                    }

                    printf("\nVoce recuperou 20 de vida!\n");
                    printf("Vida atual: %d/100\n", vida);
                }

                break;

            case 3:

                recompensa = (rand() % 3 + 1) * 10;

                moedas = moedas + recompensa;

                printf("\nVoce encontrou %d moedas!\n", recompensa);
                printf("Total de moedas: %d\n", moedas);

                break;

            case 4:

                if(vida < 20) {

                    printf("\nVoce nao tem vida suficiente!\n");

                } else {

                    vida = vida - 20;

                    printf("\nVoce enfrentou o monstro!\n");
                    printf("Voce perdeu 20 de vida.\n");

                    printf("Voce derrotou o monstro!\n");

                    moedas = moedas + 50;
                    xp = xp + 35;

                    printf("Voce ganhou 50 moedas!\n");
                    printf("Voce ganhou 35 XP!\n");

                    if(xp >= 100) {

                        xp = xp - 100;
                        nivel++;

                        printf("\nPARABENS! Voce subiu de nivel!\n");
                        printf("Nivel atual: %d\n", nivel);
                    }

                    printf("Vida atual: %d\n", vida);
                    printf("XP atual: %d/100\n", xp);
                }

                break;

            case 5:

                printf("\nSaindo do jogo...\n");

                break;

            default:

                printf("\nOpcao invalida!\n");

        }

    } while(escolha != 5);

    return 0;
}
    
