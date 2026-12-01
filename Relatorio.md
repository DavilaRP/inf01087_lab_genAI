**Parte 1:** 
- nome da ferramenta utilizada: Gemini.
- data de uso: 1 de Dezembro de 2026.
- versão gratuita ou paga: Gratuita.
- O link para sua conversa: https://share.gemini.google/zmGN5qYBLud0

**Parte 2:**
Como as respostas diferem:
A segunda resposta parece mais direcionada, já tendo o contexto que eu quero entender por ser um aluno de CIC, 
mas fora isso a resposta não parece tão diferente. Entretanto, tenho certeza que se eu tivesse dado um contexto 
mais específico (por exemplo, se eu quisesse a explicação para incluir na apresentação de um trabalho), ele 
conseguiria dar uma resposta melhor.

**Parte 3:**
_Prompt utilizado:_
"Questão 2 
Escreva um programa em C que leia do teclado três números inteiros e informe qual deles é o maior. Utilize apenas três variáveis inteiras separadas e construa as condições com operadores relacionais e lógicos (&&, ||); não é necessário (nem desejado) o uso de vetores. Caso os três valores lidos sejam iguais, o programa deve informar essa situação em vez de apontar um maior. Caso apenas dois deles sejam os maiores e iguais entre si, o programa deve informar que há empate no maior valor.

Exemplo de execução
Entre tres numeros inteiros: 4 9 7
O maior valor eh 9.

Entre tres numeros inteiros: 5 5 2
Empate: o maior valor eh 5.

Entre tres numeros inteiros: 3 3 3
Os tres valores sao iguais."

_Codigo Gerado:_
Observação: Os comentários feitos com // são meus, explicando o código, a versão original do gemini não possui documentação.
" #include <stdio.h>

int main(void) {
    int a, b, c;

    printf("Entre tres numeros inteiros: ");
    if (scanf("%d %d %d", &a, &b, &c) != 3) { // le as variaveis a, b e c com scanf.
        printf("Entrada invalida.\n"); // devolve entrada invalida se nao ler 3 valores
        return 1;
    }

    if (a == b && b == c) { // checa primeiro se todos sao iguais
        printf("Os tres valores sao iguais.\n");
    } else if (a > b && a > c) { // se nao forem, checa se a é o maior
        printf("O maior valor eh %d.\n", a);
    } else if (b > a && b > c) { // se nao for, checa b
        printf("O maior valor eh %d.\n", b);
    } else if (c > a && c > b) { // se nao for, checa c
        printf("O maior valor eh %d.\n", c);
    } else if (a == b && a > c) { // se nao for, checa se a empata com b, e ambos sao maiores que c
        printf("Empate: o maior valor eh %d.\n", a);
    } else if (a == c && a > b) { // se nao for, checa se a empata com c, e ambos sao maiores que b
        printf("Empate: o maior valor eh %d.\n", a); 
    } else { // chegando aqui, já sabemos que b == c e ambos sao maiores que a.
        printf("Empate: o maior valor eh %d.\n", b);
    }

    return 0;
}"

_Análise Crítica:_
A solução parece simples e adequada dado o enunciado do problema, inclusive sendo mais curta e compreensível do que a minha resposta.

Modificando o prompt:
"Faça o mesmo código, mas não precisa seguir as restrições. Imagine que você é um programador experiente, inclua comentários e exemplos de entradas e saídas."
Observação: Os exemplos de entradas e saídas estão na conversa, não no código!

"#include <stdio.h>

#define QTD_VALORES 3

int main(void) {
    int valores[QTD_VALORES];

    printf("Entre tres numeros inteiros: ");
    for (int i = 0; i < QTD_VALORES; i++) {
        if (scanf("%d", &valores[i]) != 1) {
            fprintf(stderr, "Erro: entrada invalida.\n");
            return 1;
        }
    }

    // Determina o maior valor percorrendo os elementos uma unica vez.
    int maior = valores[0];
    for (int i = 1; i < QTD_VALORES; i++) {
        if (valores[i] > maior) {
            maior = valores[i];
        }
    }

    // Conta quantas vezes o maior valor aparece para distinguir unico, empate ou todos iguais.
    int ocorrencias_maior = 0;
    for (int i = 0; i < QTD_VALORES; i++) {
        if (valores[i] == maior) {
            ocorrencias_maior++;
        }
    }

    if (ocorrencias_maior == QTD_VALORES) {
        printf("Os tres valores sao iguais.\n");
    } else if (ocorrencias_maior > 1) {
        printf("Empate: o maior valor eh %d.\n", maior);
    } else {
        printf("O maior valor eh %d.\n", maior);
    }

    return 0;
}"

_Respostas:_
1 - O segundo código, apesar de mais complexo, é mais fácil de ser generalizado para problemas contendo mais números, além de ser um pouco mais elegante evitando repetir um código muito parecido muitas vezes.
2 - Sim, o segundo código utiliza de funções um pouco mais complexas em C. Apesar disso, é visivelmente um código "exagerado" demais pro problema, provavelmente consequência do jeito que eu escrevi o prompt.
3 - Sim, ambas respostas.
4 - Primeiro, li os códigos e ambos pareciam adequados. Depois disso, fui pro one compiler e testei os códigos em todas as saídas possíveis.


