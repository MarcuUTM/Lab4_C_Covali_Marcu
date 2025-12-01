# Lucrarea de Laborator nr. 4

**Disciplina:** Programare în C
**Student:** Covali Marcu
**Grupa:** CR251

---

## Tema: **Alocarea dinamică a memoriei pentru tablourile bidimensionale. Utilizarea funcțiilor și a pointerilor**

## Scopul lucrării

Programarea algoritmilor de prelucrare a tablourilor bidimensionale prin utilizarea funcţiilor, pointerilor şi alocarea dinamică a memoriei pentru tablou.

## Sarcina

Pentru tabloul bidimensional dat din n linii şi m coloane să se afişeze la ecran următorul meniu de opţiuni:

1.	Alocarea dinamică a memoriei pentru tablourile bidimensionale
2.	Introducerea elementelor tabloului de la tastatură
3.	Completarea tabloului cu valori aleatorii
4.	Sortarea elementelor tabloului (cоnform variantelor)
5.	Afișarea elementelor tabloului la ecran
6.	Eliberarea memoriei alocate pentru tablou
7.	Ieșire din program

Să se elaboreze funcţiile pentru realizarea opţiunilor meniului.

## 3. Codul sursă

```c
//
// Created by Marcu Covali.
//

#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <math.h>

// Declararea funcțiilor
int** allocateMatrix(int n, int m);
void freeMatrix(int** matrix, int n);
void inputMatrix(int** matrix, int n, int m);
void randomFillMatrix(int** matrix, int n, int m);
void sortColumnsDescending(int** matrix, int n, int m);
void displayMatrix(int** matrix, int n, int m);
void displayMenu();

int main() {
    int** matrix = NULL;    // Pointerul către tabloul bidimensional
    int n = 0, m = 0;       // Dimensiunile tabloului
    float choiceF, nF, mF;  // Opțiunea din meniu float
    int choice, valid = 0;  // Opțiunea din meniu int
    int allocated = 0;      // Verificarea alocării

    // Inițializarea generatorului de numere aleatoare
    srand(time(NULL));

    system("clear");

    printf("===================================\n");
    printf("  Laborator 4 - Tablouri 2D\n");
    printf("  Varianta 6: Sortare coloane\n");
    printf("===================================\n\n");

    do {
        displayMenu();
        printf("Introduceti optiunea: ");

        valid = 0;
        while (!valid) {
            if (scanf("%f", &choiceF) == 1) {
                choice = (int)choiceF;

                // Check if there are any non-whitespace characters left in the buffer
                int c = getchar();
                int hasInvalidChars = 0;

                while (c != '\n' && c != EOF) {
                    if (c != ' ' && c != '\t') {
                        hasInvalidChars = 1;
                    }
                    c = getchar();
                }

                if (hasInvalidChars) {
                    system("clear");
                    printf("\nVă rog introduceți doar un număr întreg valid!\n\n");
                    displayMenu();
                    printf("Introduceti optiunea: ");
                } else if (choiceF != (float)choice) {
                    system("clear");
                    printf("\nVă rog introduceți un număr întreg!\n\n");
                    displayMenu();
                    printf("Introduceti optiunea: ");
                } else {
                    valid = 1;
                }
            } else {
                system("clear");

                printf("\nOpțiune invalidă! Încercați din nou.\n\n");
                displayMenu();
                printf("Introduceti optiunea: ");

                while (getchar() != '\n');
            }
        }

        system("clear");

        //printf("\n");

        switch(choice) {
            case 1:
                // Alocare dinamică
                if (allocated) {
                    printf("Memoria este deja alocată. Eliberați-o mai întâi.\n\n");
                    break;
                }

                printf("Introduceți numărul de rânduri (n): ");
                int validd = 0;
                while (!validd) {
                    float nTemp;
                    if (scanf("%f", &nTemp) == 1) {
                        n = (int)nTemp;

                        // Check if there are any non-whitespace characters left in the buffer
                        int c = getchar();
                        int hasInvalidChars = 0;

                        while (c != '\n' && c != EOF) {
                            if (c != ' ' && c != '\t') {
                                hasInvalidChars = 1;
                            }
                            c = getchar();
                        }

                        if (hasInvalidChars) {
                            system("clear");
                            printf("\nVă rog introduceți doar un număr întreg valid!\n\n");
                            printf("Introduceți numărul de rânduri (n): ");
                        } else if (nTemp != (float)n) {
                            system("clear");
                            printf("\nVă rog introduceți un număr întreg!\n\n");
                            printf("Introduceți numărul de rânduri (n): ");
                        } else {
                            validd = 1;
                        }

                    } else {
                        system("clear");

                        printf("\nOpțiune invalidă! Încercați din nou.\n\n");
                        printf("Introduceți numărul de rânduri (n): ");

                        while (getchar() != '\n');

                    }
                }

                printf("Introduceți numărul de coloane (m): ");
                validd = 0;
                while (!validd) {
                    float mTemp;
                    if (scanf("%f", &mTemp) == 1) {
                        m = (int)mTemp;

                        // Check if there are any non-whitespace characters left in the buffer
                        int c = getchar();
                        int hasInvalidChars = 0;

                        while (c != '\n' && c != EOF) {
                            if (c != ' ' && c != '\t') {
                                hasInvalidChars = 1;
                            }
                            c = getchar();
                        }

                        if (hasInvalidChars) {
                            system("clear");
                            printf("\nVă rog introduceți doar un număr întreg valid!\n\n");
                            printf("Introduceți numărul de coloane (m): ");
                        } else if (mTemp != (float)m) {
                            system("clear");
                            printf("\nVă rog introduceți un număr întreg!\n\n");
                            printf("Introduceți numărul de coloane (m): ");
                        } else {
                            validd = 1;
                        }

                    } else {
                        system("clear");

                        printf("\nOpțiune invalidă! Încercați din nou.\n\n");
                        printf("Introduceți numărul de coloane (m): ");

                        while (getchar() != '\n');

                    }
                }

                if (n <= 0 || m <= 0) {
                    printf("Dimensiunile trebuie să fie pozitive!\n\n");
                    break;
                }

                matrix = allocateMatrix(n, m);
                if (matrix != NULL) {
                    allocated = 1;
                    printf("Memorie alocată cu succes pentru tablou %dx%d\n\n", n, m);
                } else {
                    printf("Eroare la alocarea memoriei!\n\n");
                }
                break;

            case 2:
                // Introducere manuală
                if (!allocated) {
                    printf("Mai întâi alocați memoria (opțiunea 1)!\n\n");
                    break;
                }
                inputMatrix(matrix, n, m);
                break;

            case 3:
                // Umplere aleatoare
                if (!allocated) {
                    printf("Mai întâi alocați memoria (opțiunea 1)!\n\n");
                    break;
                }
                randomFillMatrix(matrix, n, m);
                printf("Tabloul a fost umplut cu valori aleatoare.\n\n");
                break;

            case 4:
                // Sortare coloane
                if (!allocated) {
                    printf("Mai întâi alocați memoria (opțiunea 1)!\n\n");
                    break;
                }
                printf("Tabloul înainte de sortare:\n");
                displayMatrix(matrix, n, m);

                sortColumnsDescending(matrix, n, m);

                printf("Tabloul după sortarea coloanelor în ordine descrescătoare:\n");
                displayMatrix(matrix, n, m);
                break;

            case 5:
                // Afișare
                if (!allocated) {
                    printf("Mai întâi alocați memoria (opțiunea 1)!\n\n");
                    break;
                }
                displayMatrix(matrix, n, m);
                break;

            case 6:
                // Eliberare memorie
                if (!allocated) {
                    printf("Nu există memorie alocată.\n\n");
                    break;
                }
                freeMatrix(matrix, n);
                matrix = NULL;
                allocated = 0;
                n = 0;
                m = 0;
                printf("Memoria a fost eliberată cu succes.\n\n");
                break;

            case 0:
                // Ieșire
                if (allocated) {
                    freeMatrix(matrix, n);
                    printf("Memoria a fost eliberată.\n");
                }
                printf("Program încheiat.\n");
                break;

            default:
                printf("Opțiune invalidă! Încercați din nou.\n\n");
        }
    } while(choice != 0);

    return 0;
}

void displayMenu() {
    printf("========== MENIU ==========\n");
    printf("1. Alocare dinamică a memoriei\n");
    printf("2. Introducere manuală a elementelor\n");
    printf("3. Umplere cu valori aleatoare\n");
    printf("4. Sortare coloane (descrescător)\n");
    printf("5. Afișare tablou\n");
    printf("6. Eliberare memorie\n");
    printf("0. Ieșire\n");
    printf("===========================\n");
}

int** allocateMatrix(int n, int m) {
    // Alocăm memorie pentru vectorul de pointeri (rânduri)
    int** matrix = (int**)malloc(n * sizeof(int*));

    if (matrix == NULL) {
        return NULL;
    }

    // Alocăm memorie pentru fiecare rând
    for (int i = 0; i < n; i++) {
        matrix[i] = (int*)malloc(m * sizeof(int));

        if (matrix[i] == NULL) {
            // Dacă alocarea eșuează, eliberăm memoria deja alocată
            for (int j = 0; j < i; j++) {
                free(matrix[j]);
            }
            free(matrix);
            return NULL;
        }
    }

    return matrix;
}

void freeMatrix(int** matrix, int n) {
    if (matrix == NULL) {
        return;
    }

    // Eliberăm fiecare rând
    for (int i = 0; i < n; i++) {
        free(matrix[i]);
    }

    // Eliberăm vectorul de pointeri
    free(matrix);
}

void inputMatrix(int** matrix, int n, int m) {
    printf("Introduceți elementele tabloului:\n");

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            int valid = 0;

            while (!valid) {
                printf("Element[%d][%d] = ", i, j);

                float tempValue;
                if (scanf("%f", &tempValue) == 1) {
                    matrix[i][j] = (int)tempValue;

                    // Check if there are any non-whitespace characters left in the buffer
                    int c = getchar();
                    int hasInvalidChars = 0;

                    while (c != '\n' && c != EOF) {
                        if (c != ' ' && c != '\t') {
                            hasInvalidChars = 1;
                        }
                        c = getchar();
                    }

                    if (hasInvalidChars) {
                        printf("Introduceți doar un număr întreg valid!\n");
                    } else if (tempValue != (float)matrix[i][j]) {
                        printf("Introduceți un număr întreg!\n");
                    } else {
                        valid = 1;
                    }
                } else {
                    printf("Opțiune invalidă! Încercați din nou.\n");
                    while (getchar() != '\n');
                }
            }
        }
    }

    printf("Elementele au fost introduse cu succes.\n\n");
}

void randomFillMatrix(int** matrix, int n, int m) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            // Generăm valori între 1 și 100
            matrix[i][j] = rand() % 100 + 1;
        }
    }
}

void sortColumnsDescending(int** matrix, int n, int m) {
    // Parcurgem fiecare coloană
    for (int col = 0; col < m; col++) {
        // Aplicăm Selection Sort pe coloana curentă
        for (int i = 0; i < n - 1; i++) {
            // Găsim poziția elementului maxim din porțiunea nesortată
            int maxIndex = i;

            for (int j = i + 1; j < n; j++) {
                if (matrix[j][col] > matrix[maxIndex][col]) {
                    maxIndex = j;
                }
            }

            // Schimbăm elementul maxim cu primul element din porțiunea nesortată
            if (maxIndex != i) {
                int temp = matrix[i][col];
                matrix[i][col] = matrix[maxIndex][col];
                matrix[maxIndex][col] = temp;
            }
        }
    }
}

void displayMatrix(int** matrix, int n, int m) {
    printf("Tabloul %dx%d:\n", n, m);

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            printf("%4d ", matrix[i][j]);
        }
        printf("\n");
    }

    printf("\n");
}
```
