# 3. Projeto Prático: Simulando nosso Primeiro SO em Lote

Este projeto tem como objetivo solidificar os conceitos históricos de Sistemas Operacionais, recriando em C# a lógica de um dos primeiros e mais importantes tipos de SO: o Sistema em Lote (Batch).

### O Conceito
Nos sistemas em lote, não havia interação com o usuário durante a execução. O programador entregava um "lote" de "trabalhos" (jobs), e o SO, chamado de "monitor", executava um de cada vez, sequencialmente.

Nosso simulador terá duas fases:
1.  **Fase de Submissão:** O usuário cadastra uma lista de "trabalhos" a serem executados.
2.  **Fase de Processamento:** O nosso "SO Monitor" assume, executando cada trabalho em ordem, sem intervenção, até o fim.

### O Código-Fonte Comentado em C#

```csharp
// Nome do arquivo: Program.cs

using System;
using System.Collections.Generic;
using System.Threading;

class Program
{
    // Listas "paralelas" para representar nosso lote de trabalhos.
    static List<string> tiposDeTarefa = new List<string>();
    static List<string> parametrosDaTarefa = new List<string>();

    static void Main(string[] args)
    {
        // FASE 1: O operador humano submete os jobs para o lote
        ColetarJobs();

        // FASE 2: O "Monitor" do SO assume e processa o lote
        ProcessarLote();

        Console.WriteLine("\n[SISTEMA] Processamento do lote concluído. Pressione qualquer tecla para finalizar.");
        Console.ReadKey();
    }

    // Método responsável por interagir com o usuário e montar o lote.
    static void ColetarJobs()
    {
        Console.WriteLine("--- SIMULADOR DE SO EM LOTE: MODO DE SUBMISSÃO ---");
        Console.WriteLine("Cadastre os trabalhos (jobs). Digite 'iniciar' para o SO começar o processamento.");
        Console.WriteLine("Formatos válidos: PRINT 'seu texto', WAIT 'segundos', CALC 'numero+numero'");

        while (true)
        {
            Console.Write("\nPróximo Job > ");
            string entrada = Console.ReadLine();

            if (entrada.ToLower() == "iniciar")
            {
                Console.WriteLine("[OPERADOR] Lote finalizado. Entregando para o Sistema Operacional...");
                Thread.Sleep(1500); 
                break; 
            }

            string[] partes = entrada.Split(new char[] { ' ' }, 2);
            if (partes.Length < 2)
            {
                Console.WriteLine("[ERRO] Comando inválido. Use o formato: TIPO 'parâmetro'.");
                continue;
            }

            string tipo = partes[0].ToUpper();
            string parametro = partes[1];

            tiposDeTarefa.Add(tipo);
            parametrosDaTarefa.Add(parametro);
            Console.WriteLine("=> Job adicionado com sucesso ao lote!");
        }
    }

    // Método que simula o Monitor do SO processando a fila de trabalhos.
    static void ProcessarLote()
    {
        Console.Clear();
        Console.WriteLine("\n--- SIMULADOR DE SO EM LOTE: MODO DE PROCESSAMENTO ---");
        Console.WriteLine($"[MONITOR] Iniciando processamento de {tiposDeTarefa.Count} jobs às {DateTime.Now}");
        Console.WriteLine("========================================================\n");
        Thread.Sleep(2000);

        for (int i = 0; i < tiposDeTarefa.Count; i++)
        {
            Console.WriteLine($"[JOB {i + 1} de {tiposDeTarefa.Count}] -> Carregando job do tipo '{tiposDeTarefa[i]}'...");
            Thread.Sleep(500);

            switch (tiposDeTarefa[i])
            {
                case "PRINT":
                    Console.WriteLine($"[SAÍDA DO JOB] >>> {parametrosDaTarefa[i]}");
                    break;
                case "WAIT":
                    int segundos = int.Parse(parametrosDaTarefa[i]);
                    Console.WriteLine($"[EXECUÇÃO] >>> O job está em execução por {segundos} segundo(s)...");
                    Thread.Sleep(segundos * 1000);
                    break;
                case "CALC":
                    string[] numeros = parametrosDaTarefa[i].Split('+');
                    int resultado = int.Parse(numeros[0]) + int.Parse(numeros[1]);
                    Console.WriteLine($"[SAÍDA DO JOB] >>> Resultado do cálculo: {resultado}");
                    break;
                default:
                    Console.WriteLine($"[ERRO NO JOB] >>> Tipo de job '{tiposDeTarefa[i]}' desconhecido. Job ignorado.");
                    break;
            }
            Console.WriteLine($"[JOB {i + 1}] -> Concluído.\n");
            Thread.Sleep(1000);
        }
        Console.WriteLine("========================================================");
    }
}