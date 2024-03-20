André Araujo Haritov Cizotti || RA: 10409439
Samuel Lopes Pereira || RA: 10403767

#include <stdio.h>
#include <sys/types.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int value = 5;
    int pipefd[2]; // Array para os descritores do pipe
    pid_t pid;

    if (pipe(pipefd) == -1) { // Criando o pipe
        perror("pipe");
        return 1;
    }

    pid = fork();

    if (pid == -1) {
        perror("fork");
        return 1;
    }

    if (pid == 0) { // Processo filho
        close(pipefd[0]); // Fecha o descritor de leitura do pipe
        value += 15;
        // Escreve o valor atualizado no pipe
        write(pipefd[1], &value, sizeof(value));
        close(pipefd[1]); // Fecha o descritor de escrita do pipe
        return 0;
    } else { // Processo pai
        close(pipefd[1]); // Fecha o descritor de escrita do pipe
        wait(NULL);

        // Lê o valor atualizado do pipe
        read(pipefd[0], &value, sizeof(value));
        close(pipefd[0]); // Fecha o descritor de leitura do pipe

        printf("PARENT: value = %d\n", value);
        return 0;
    }
}


![image](https://github.com/andreczz/Lab02-pipes/assets/145213573/030c4931-42e1-4d36-99b0-f0a1d5398914)
