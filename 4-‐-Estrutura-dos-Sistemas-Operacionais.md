# 2. Estrutura dos Sistemas Operacionais

Na aula passada, vimos que o SO atua como um gerente e uma máquina estendida. Hoje, vamos abrir o "capô" para entender como ele é organizado por dentro e como os aplicativos "conversam" com ele.

---

### A Ponte entre Mundos: Serviços e Chamadas de Sistema (System Calls)

Um SO oferece um conjunto de **serviços** essenciais, como execução de programas, operações de E/S, manipulação de arquivos, comunicação e detecção de erros. Mas como um aplicativo solicita um desses serviços ao kernel?

A resposta é: através das **Chamadas de Sistema (System Calls)**.

> **Chamada de Sistema:** É o mecanismo pelo qual um programa em execução solicita um serviço ao kernel do SO. É a ponte fundamental entre o **modo de usuário** (onde os aplicativos rodam com privilégios limitados) e o **modo kernel** (onde o SO tem controle total sobre o hardware).

Quando uma *system call* é feita, o controle passa do programa para o SO, a CPU muda para o modo kernel, o SO executa a tarefa e, ao terminar, devolve o controle ao programa.

---

### "Plantas" do Sistema: Estruturas de SO

Existem diferentes "plantas" ou arquiteturas para construir um SO, cada uma com vantagens e desvantagens.

#### a) Estrutura Monolítica
* **A Ideia:** O SO inteiro é escrito como um único grande programa. Todos os serviços rodam juntos no modo kernel.
* **Analogia:** Uma casa de um único cômodo gigante.
* **Vantagens:** Comunicação interna extremamente rápida.
* **Desvantagens:** Difícil de manter (código espaguete); uma falha em uma pequena parte pode derrubar o sistema inteiro.
* **Exemplos:** MS-DOS, UNIX original. O **Linux**, embora hoje seja modular, é fundamentalmente monolítico.

#### b) Estrutura em Camadas (Layered)
* **A Ideia:** O sistema é dividido em uma hierarquia de camadas. Cada camada só pode usar os serviços da camada imediatamente abaixo dela.
* **Analogia:** Um prédio de apartamentos.
* **Vantagens:** Design limpo e organizado, facilitando a depuração.
* **Desvantagens:** Pode ser ineficiente devido à sobrecarga de ter que passar por múltiplas camadas.
* **Exemplos:** Sistema THE (histórico).

#### c) Estrutura Microkernel
* **A Ideia:** O kernel é o menor possível, contendo apenas o essencial (gerenciamento de processos e comunicação). Serviços como drivers e sistemas de arquivos rodam como processos de usuário.
* **Analogia:** Um governo federal mínimo, com a maioria dos serviços "terceirizados".
* **Vantagens:** Mais seguro e estável (se um driver falha, o sistema não para).
* **Desvantagens:** O desempenho pode ser um problema devido à comunicação mais lenta entre processos.
* **Exemplos:** QNX, Minix.

#### d) Estrutura Híbrida / Modular
* **A Ideia:** Uma abordagem pragmática que combina uma base monolítica (para desempenho) com a capacidade de carregar módulos (como drivers) dinamicamente.
* **Analogia:** Uma casa monolítica com paredes de "drywall" que podem ser adicionadas ou removidas.
* **Exemplos:** Praticamente todos os SOs modernos: Windows, macOS e Linux (que é um **kernel monolítico modular**).

---

### Atividade Prática: Explorando a Estrutura do Linux

1.  **Vendo as System Calls em Ação:**
    * Abra o terminal e execute `strace ls`. A enorme quantidade de texto que aparece é a "conversa" secreta entre o aplicativo `ls` e o kernel do Linux. Cada linha é uma chamada de sistema!

2.  **Navegando na "Planta" do Sistema (FHS):**
    * O Linux organiza seus diretórios de forma padronizada. Explore alguns deles com `cd` e `ls`:
        * `/bin`: Contém programas (binários) essenciais.
        * `/etc`: Contém os arquivos de configuração do sistema.
        * `/home`: Diretórios pessoais dos usuários.
        * `/var/log`: Arquivos de log do sistema.
        * `/dev`: Arquivos que representam os dispositivos de hardware.

3.  **Usando o Manual Interno:**
    * Para saber o que qualquer comando faz, use o comando `man`.
    * Experimente: `man ls` ou `man cd`. Para sair, aperte `q`.

---
[[Voltar para a Página Inicial|Home]]