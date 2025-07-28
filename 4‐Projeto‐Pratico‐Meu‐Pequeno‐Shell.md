# Projeto Prático: Meu Pequeno Shell

Este projeto foi desenhado para conectar os conceitos teóricos da **Aula 2 - Estrutura dos Sistemas Operacionais** com a prática da programação em C#.

### Objetivo do Projeto

O objetivo é criar um "shell" (interpretador de comandos em modo texto) simples que executa operações básicas de arquivos e diretórios. A principal finalidade pedagógica é demonstrar como as funções de alto nível de uma linguagem de programação (C#) são, na verdade, uma **abstração** para as **chamadas de sistema (System Calls)** que interagem com o kernel do Sistema Operacional.

### Conceitos de Sistemas Operacionais Abordados

* **Chamadas de Sistema (System Calls):** O projeto torna visível a camada de comunicação entre o aplicativo e o SO, explicando quais *system calls* provavelmente são executadas para cada comando.
* **Abstração (Máquina Estendida):** É a demonstração perfeita deste conceito. Vemos como uma função simples como `File.WriteAllText()` esconde toda a complexidade das chamadas `openat()`, `write()` e `close()` que acontecem nos bastidores.
* **Serviços do SO:** Cada comando do nosso shell (`ler`, `escrever`, `info`) representa um serviço fundamental que o SO oferece para a manipulação de arquivos e diretórios.

### Como o Programa Funciona?

O shell opera em um loop infinito, aguardando a entrada do usuário. Cada comando é processado da seguinte forma:

1.  A entrada do usuário é lida (ex: `ler meu_arquivo.txt`).
2.  A entrada é dividida em um **comando** (`ler`) e seus **argumentos** (`meu_arquivo.txt`).
3.  Um `switch` direciona a execução para o método C# correspondente.
4.  O método executa a ação usando as bibliotecas `System.IO`.
5.  **Crucialmente**, após a execução, uma mensagem informativa é exibida, explicando as prováveis *system calls* envolvidas.

#### Análise dos Comandos

| Comando do Shell | Exemplo de Uso | Função C# (.NET) | System Calls Prováveis (Linux) |
| :--- | :--- | :--- | :--- |
| `ler` | `ler arquivo.txt` | `File.ReadAllText()` | `openat`, `read`, `close` |
| `escrever` | `escrever arq.txt "olá"` | `File.WriteAllText()` | `openat` (com flags), `write`, `close` |
| `info` | `info arquivo.txt` | `new FileInfo()` | `stat` ou `fstat` |
| `criar_dir` | `criar_dir nova_pasta` | `Directory.CreateDirectory()` | `mkdir` |
| `listar` | `listar .` | `Directory.GetFileSystemEntries()` | `getdents64`, `opendir`, `readdir` |

### Como Compilar e Executar?

**1. Usando a linha de comando (.NET CLI):**
   * Navegue até a pasta do projeto.
   * Execute o comando `dotnet run`.

**2. Usando o Visual Studio:**
   * Abra o arquivo de solução (`.sln`).
   * Pressione F5 ou clique no botão "Start" para compilar e executar o projeto.

### O Código-Fonte Completo e Comentado

```csharp
// Nome do arquivo: Program.cs
// Projeto: Meu Pequeno Shell - Explorando Chamadas de Sistema em C#

using System;
using System.IO; 
using System.Linq;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("--- Meu Pequeno Shell em C# ---");
        Console.WriteLine("Digite 'ajuda' para ver a lista de comandos ou 'sair' para terminar.");

        while (true)
        {
            Console.Write("\n> ");
            string entrada = Console.ReadLine();
            if (string.IsNullOrWhiteSpace(entrada)) continue;

            string[] partes = entrada.Split(new char[] { ' ' }, 2);
            string comando = partes[0].ToLower();
            string[] argumentos = partes.Length > 1 ? partes.Skip(1).ToArray() : new string[0];

            switch (comando)
            {
                case "ler":
                    if (argumentos.Length > 0) LerArquivo(argumentos[0]);
                    else Console.WriteLine("[ERRO] Uso: ler <caminho_do_arquivo>");
                    break;
                case "escrever":
                     if (argumentos.Length > 0)
                     {
                         string[] argsEscrita = argumentos[0].Split(new char[] { '\"' }, StringSplitOptions.RemoveEmptyEntries);
                         if (argsEscrita.Length >= 2) EscreverArquivo(argsEscrita[0].Trim(), argsEscrita[1]);
                         else Console.WriteLine("[ERRO] Uso: escrever <caminho> \"texto para salvar\"");
                     }
                     else Console.WriteLine("[ERRO] Uso: escrever <caminho> \"texto para salvar\"");
                    break;
                case "info":
                    if (argumentos.Length > 0) InfoArquivo(argumentos[0]);
                    else Console.WriteLine("[ERRO] Uso: info <caminho_do_arquivo>");
                    break;
                case "criar_dir":
                    if (argumentos.Length > 0) CriarDiretorio(argumentos[0]);
                    else Console.WriteLine("[ERRO] Uso: criar_dir <caminho_do_diretorio>");
                    break;
                case "listar":
                    if (argumentos.Length > 0) ListarDiretorio(argumentos[0]);
                    else Console.WriteLine("[ERRO] Uso: listar <caminho_do_diretorio>");
                    break;
                case "ajuda":
                    MostrarAjuda();
                    break;
                case "sair":
                    Console.WriteLine("Saindo do shell...");
                    return;
                default:
                    Console.WriteLine($"[ERRO] Comando '{comando}' desconhecido.");
                    break;
            }
        }
    }

    static void LerArquivo(string caminho)
    {
        Console.WriteLine($"[AÇÃO] Lendo o arquivo: {caminho}");
        try
        {
            string conteudo = File.ReadAllText(caminho);
            Console.WriteLine("--- Conteúdo do Arquivo ---\n" + conteudo + "\n--------------------------");
            Console.WriteLine("\n[INSIGHT DO SO] Para esta ação, as system calls prováveis foram: openat(), read(), close().");
        }
        catch (Exception ex) { Console.WriteLine($"[ERRO DO SO] {ex.Message}"); }
    }

    static void EscreverArquivo(string caminho, string texto)
    {
        Console.WriteLine($"[AÇÃO] Escrevendo no arquivo: {caminho}");
        try
        {
            File.WriteAllText(caminho, texto);
            Console.WriteLine("Arquivo salvo com sucesso!");
            Console.WriteLine("\n[INSIGHT DO SO] As system calls prováveis foram: openat() (com flags de escrita), write(), close().");
        }
        catch (Exception ex) { Console.WriteLine($"[ERRO DO SO] {ex.Message}"); }
    }
    
    static void InfoArquivo(string caminho)
    {
        Console.WriteLine($"[AÇÃO] Obtendo informações de: {caminho}");
        try
        {
            FileInfo info = new FileInfo(caminho);
            if (info.Exists)
            {
                Console.WriteLine($"Tamanho: {info.Length} bytes\nData de Criação: {info.CreationTime}\nÚltimo Acesso: {info.LastAccessTime}");
                Console.WriteLine("\n[INSIGHT DO SO] Esta ação geralmente envolve a system call stat() ou fstat().");
            }
            else { Console.WriteLine("[ERRO DO SO] O arquivo não existe."); }
        }
        catch (Exception ex) { Console.WriteLine($"[ERRO DO SO] {ex.Message}"); }
    }
    
    static void CriarDiretorio(string caminho)
    {
        Console.WriteLine($"[AÇÃO] Criando diretório: {caminho}");
        try
        {
            Directory.CreateDirectory(caminho);
            Console.WriteLine("Diretório criado com sucesso!");
            Console.WriteLine("\n[INSIGHT DO SO] A criação de um diretório é feita pela system call mkdir().");
        }
        catch (Exception ex) { Console.WriteLine($"[ERRO DO SO] {ex.Message}"); }
    }

    static void ListarDiretorio(string caminho)
    {
        Console.WriteLine($"[AÇÃO] Listando conteúdo de: {caminho}");
        try
        {
            string[] entradas = Directory.GetFileSystemEntries(caminho);
            Console.WriteLine("--- Conteúdo do Diretório ---");
            foreach (string entrada in entradas) { Console.WriteLine(Path.GetFileName(entrada)); }
            Console.WriteLine("-----------------------------");
            Console.WriteLine("\n[INSIGHT DO SO] Esta ação envolve chamadas como opendir(), readdir() e closedir().");
        }
        catch (Exception ex) { Console.WriteLine($"[ERRO DO SO] {ex.Message}"); }
    }

    static void MostrarAjuda()
    {
        Console.WriteLine("\n--- Comandos Disponíveis ---");
        Console.WriteLine("ler <caminho>               - Lê o conteúdo de um arquivo.");
        Console.WriteLine("escrever <caminho> \"texto\"  - Escreve um texto em um arquivo.");
        Console.WriteLine("info <caminho>                - Mostra informações de um arquivo.");
        Console.WriteLine("criar_dir <caminho>           - Cria um novo diretório.");
        Console.WriteLine("listar <caminho>              - Lista o conteúdo de um diretório.");
        Console.WriteLine("ajuda                         - Mostra esta lista de comandos.");
        Console.WriteLine("sair                          - Encerra o programa.");
        Console.WriteLine("--------------------------");
    }
}
```

### Desafios e Próximos Passos
Tente estender a funcionalidade do shell!
* Implemente um comando `remover <caminho>` para apagar arquivos.
* Implemente um comando `copiar <origem> <destino>` para copiar arquivos.
* Melhore o tratamento de erros para exceções específicas, como `FileNotFoundException`.

---
[[Voltar para a Página Inicial|Home]]