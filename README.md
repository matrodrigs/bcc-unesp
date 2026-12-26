<h1 align="center">BCC · UNESP Bauru</h1>

<p align="center">Exercícios e projetos da minha graduação em Ciência da Computação.</p>

<p align="center">
  <samp><a href="#disciplinas">Disciplinas</a> · <a href="#projetos-em-destaque">Projetos</a> · <a href="#listas">Listas</a> · <a href="#como-executar">Como executar</a></samp>
</p>

## Disciplinas

| Disciplina | Acesso direto |
| --- | --- |
| [Arquitetura de Computadores](arquitetura-de-computadores) | [Diagrama do computador com 8031](arquitetura-de-computadores/projeto-computador-8031.pdf) |
| [Estrutura de Dados I](estrutura-de-dados-1) | 12 exercícios em C sobre [listas encadeadas](estrutura-de-dados-1/lista-01), [pilhas e filas](estrutura-de-dados-1/lista-02) |
| [Lógica Computacional](logica-computacional) | [Silogismos categóricos](logica-computacional/silogismos-categoricos.pdf) |
| [Programação Orientada a Objetos](programacao-orientada-a-objetos) | 10 listas em Java e [apostila de POO](programacao-orientada-a-objetos/apostila-poo-java.pdf) |

## Projetos em destaque

- **[Delivery System](programacao-orientada-a-objetos/lista-08/DeliverySystemGuiAndDB/README.md)** começou [no terminal](programacao-orientada-a-objetos/lista-02/DeliverySystem), ganhou [uma interface Swing](programacao-orientada-a-objetos/lista-07/DeliverySystemGui) e passou a salvar pedidos em um banco HSQLDB.
- **[Simulador de tarefas](estrutura-de-dados-1/lista-02/Ex9.c)** guarda as tarefas pendentes em um deque e as concluídas em outro. O comando `undo` devolve a última tarefa à fila.
- **[Jogo da velha em rede](programacao-orientada-a-objetos/lista-10/JogoDaVelha/README.md)** conecta dois jogadores a um servidor Java por meio de sockets.

## Listas

<details>
<summary><strong>Estrutura de Dados I</strong> · 2 listas em C</summary>

| Lista | Conteúdo |
| --- | --- |
| [01](estrutura-de-dados-1/lista-01) | Inserção ordenada, listas encadeadas e duplamente encadeadas |
| [02](estrutura-de-dados-1/lista-02) | Pilhas, filas, deques, escalonamento e avaliação de expressões |

</details>

<details>
<summary><strong>Programação Orientada a Objetos</strong> · 10 listas em Java</summary>

| Lista | Conteúdo |
| --- | --- |
| [01](programacao-orientada-a-objetos/lista-01) | Vetores, matrizes e cadastro de alunos com `StudentsManager` |
| [02](programacao-orientada-a-objetos/lista-02) | Modelagem de pedidos no Delivery System |
| [03](programacao-orientada-a-objetos/lista-03) | Exceções, validação de entradas e encapsulamento de vetores |
| [04](programacao-orientada-a-objetos/lista-04) | Implementação de coleções |
| [05](programacao-orientada-a-objetos/lista-05) | Primeiras interfaces em Swing |
| [06](programacao-orientada-a-objetos/lista-06) | Tratamento de eventos em calculadoras e editor de texto |
| [07](programacao-orientada-a-objetos/lista-07) | Interface gráfica do Delivery System |
| [08](programacao-orientada-a-objetos/lista-08) | Persistência de dados com HSQLDB e DAO |
| [09](programacao-orientada-a-objetos/lista-09) | Threads, concorrência e sincronização com Swing · [Lista em PDF](programacao-orientada-a-objetos/lista-09/lista-09.pdf) |
| [10](programacao-orientada-a-objetos/lista-10) | Comunicação entre cliente e servidor no jogo da velha |

</details>

## Como executar

Clone o repositório com Git. Cada exemplo abaixo começa na raiz de `bcc-unesp`.

```bash
git clone https://github.com/matrodrigs/bcc-unesp.git
cd bcc-unesp
```

### Java · Equações do segundo grau

Com o [JDK 11 ou superior](https://adoptium.net/temurin/releases/?version=11), compile e execute [Solver.java](programacao-orientada-a-objetos/lista-03/Solver.java).

```bash
cd programacao-orientada-a-objetos/lista-03
javac Solver.java
java Solver
```

Digite os coeficientes `1`, `-5` e `6`, um por vez. As raízes esperadas são `3` e `2`.

### C · Inserção ordenada

Compile [Ex1.c](estrutura-de-dados-1/lista-01/Ex1.c) com GCC ou substitua `gcc` por `clang`.

```bash
cd estrutura-de-dados-1/lista-01
gcc Ex1.c -o ex1
./ex1
```

No Windows, execute `.\ex1.exe`. Alguns exercícios usam funções específicas do Windows ou de sistemas POSIX.

### Organização dos arquivos

Cada programa é independente. Os exercícios avulsos ficam em `disciplina/lista`. Projetos com várias classes ou bibliotecas ficam em `disciplina/lista/projeto` e podem ter instruções próprias no README da pasta.

## Licença

Conteúdo disponível sob a [licença MIT](LICENSE).

<sub>Organizado por <a href="https://github.com/matrodrigs">Mateus Rodrigues</a>.</sub>
