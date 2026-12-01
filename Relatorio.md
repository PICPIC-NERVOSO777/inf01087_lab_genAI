# Relatorio de Aula - 
## Um relatorio da aula de Introdução a Ciência da Computação

### **Pedi para a IA (Gemini) que me "explique de forma conceitual uma introdução a arquitetura de computadores" e ela me entregou a seguinte resposta:** ###

**Arquitetura de computadores** é o projeto estrutural e funcional que define como os componentes de hardware cooperam para executar instruções e transformar dados. Em essência, ela faz a ponte entre o **software** (programas, lógica e abstrações) e o **hardware físico** (transistores, circuitos, barramentos e memória).

Para entender o funcionamento geral, vale observar o diagrama comparativo abaixo, que contrasta a **Von Neumann Architecture** (memória unificada para instruções e dados sobre barramentos compartilhados) com a **Harvard Architecture** (memórias e barramentos separados para instruções e dados).

---

### Pilares conceituais da arquitetura

* **Modelo de execução e memória:** Define como instruções e dados são armazenados, endereçados e buscados. Na arquitetura de von Neumann, código e dados dividem o mesmo espaço de endereçamento, o que traz flexibilidade mas cria disputa pelo barramento.
* **Unidade Central de Processamento (CPU):** Coordena o ciclo de busca, decodificação e execução de instruções. Combina a ULA, a unidade de controle e os registradores.
* **Hierarquia de memória:** Equilibra velocidade, capacidade e custo. Registradores e caches ficam próximos ao núcleo para acesso imediato, enquanto a memória principal (RAM) e o armazenamento persistente (SSD) guardam volumes maiores a custos menores por byte.
* **Barramentos e interconexão:** São os canais por onde trafegam endereços de memória, dados e sinais de controle entre CPU, memória e periféricos. A largura e a frequência desses caminhos limitam a taxa de transferência do sistema.
* **Entrada e saída (E/S) e interrupções:** Permitem que o computador interaja com dispositivos externos, rede e armazenamento sem que a CPU precise desperdiçar ciclos verificando cada dispositivo o tempo todo.

---

### Arquitetura (ISA) vs. microarquitetura

| Aspecto | Arquitetura (ISA) | Microarquitetura |
| --- | --- | --- |
| **Foco** | Contrato visível ao software e ao compilador | Implementação física interna do processador |
| **O que define** | Conjunto de instruções, registradores, tipos de dados e modos de endereçamento | pipeline, previsão de desvios, caches e execução fora de ordem |
| **Estabilidade** | Tende a permanecer compatível entre gerações | Muda frequentemente para ganhar desempenho ou eficiência energética |

### Por que esse conceito importa na prática

Compreender arquitetura de computadores explica por que dois algoritmos com a mesma complexidade teórica podem ter tempos de execução bem diferentes. Padrões de acesso contíguos à memória aproveitam melhor as linhas de cache, desvios imprevisíveis penalizam o pipeline e o uso explícito de ponteiros ou estruturas compactas reflete diretamente como o programa ocupa endereços e trafega pelos barramentos.

---

### **Em seguida pedi para ele " deixe mais sucinto ou mais facil de entender para quem esta entrando na area" e me entregou a seguinte resposta:**

**Arquitetura de computadores** é o projeto que define como as partes físicas de um computador se organizam e trabalham juntas para rodar programas. Ela liga o código que você escreve ao hardware que executa.

Para quem está começando, os pontos centrais são:

* **CPU:** O "cérebro" que busca, entende e executa cada instrução do programa.
* **Memória e armazenamento:** Guardam instruções e dados em camadas — do acesso ultra-rápido e pequeno (registradores e cache) até o espaço maior e mais lento (RAM e SSD).
* **Barramentos:** Os "caminhos" que transportam dados, endereços e sinais entre CPU, memória e periféricos.
* **Entrada e saída:** Como o sistema fala com teclado, tela, disco e rede sem travar a CPU esperando respostas.
* **ISA vs. microarquitetura:** A **ISA** é a "linguagem" de comandos que o software enxerga; a **microarquitetura** é o jeito físico como o chip executa esses comandos por dentro.

Na prática, entender isso ajuda a enxergar por que um código que lê dados em sequência costuma rodar mais rápido do que outro que pula de endereço em endereço na memória.

### **Com o novo prompt do gemini resumiu e explicou de forma mais facil o que eu pedi de primeira de modo que qualquer um entenda mesmo que não saiba o que é a arquitetura de computadores alem de usar exemplos praticos.**

---

### **Pedi ao Gemini que "crie um pequeno programa(idependente da linguagem)" e ele me fornceu o seguinte codigo em python:**

```
def calcular_conta():
    print("=== Calculadora de Conta e Gorjeta ===")
    
    try:
        valor_conta = float(input("Valor total da conta (R$): "))
        porcentagem_gorjeta = float(input("Porcentagem da gorjeta (ex: 10): "))
        num_pessoas = int(input("Dividir por quantas pessoas? "))

        if valor_conta <= 0 or porcentagem_gorjeta < 0 or num_pessoas <= 0:
            print("Erro: insira valores positivos válidos.")
            return

        gorjeta = valor_conta * (porcentagem_gorjeta / 100)
        total_final = valor_conta + gorjeta
        por_pessoa = total_final / num_pessoas

        print("\n--- Resumo ---")
        print(f"Gorjeta: R$ {gorjeta:.2f}")
        print(f"Total com gorjeta: R$ {total_final:.2f}")
        print(f"Valor por pessoa: R$ {por_pessoa:.2f}")

    except ValueError:
        print("Erro: digite apenas números válidos (use ponto para decimais, ex: 45.50).")


if __name__ == "__main__":
    calcular_conta()
```

**Explicação:**

input(): lê o que o usuário digita no terminal e converte para número decimal (float) ou inteiro (int).

try / except: evita que o programa quebre se alguém digitar letras em vez de números.

Fórmulas e formatação: calcula a gorjeta, soma ao total, divide pelo número de pessoas e formata tudo com duas casas decimais (.2f).

**Análise:**

O programa foi simples e resumido e para a ideia de solução a ser resolvido ele entregou um bom codígo.

---

### **Pedi para ele atualizar o programa inserindo comentários, exemplos de entrada e saída e tratamento de erros e ele me entregou:**

Aqui está a versão atualizada do programa em **Python**, agora com **comentários explicativos**, **tratamento de erros mais completo** (incluindo `ValueError`, `ZeroDivisionError`, `KeyboardInterrupt` e `EOFError`) e **exemplos de entrada e saída**.

```
def ler_float_positivo(mensagem: str, permitir_zero: bool = False) -> float:
    """Lê um número decimal positivo (ou zero, se permitido) com validação."""
    while True:
        try:
            # Remove espaços extras e aceita vírgula ou ponto como separador decimal
            texto = input(mensagem).strip().replace(",", ".")
            valor = float(texto)

            # Verifica se o valor respeita o limite mínimo permitido
            if permitir_zero and valor < 0:
                print("Erro: o valor não pode ser negativo. Tente novamente.")
                continue
            if not permitir_zero and valor <= 0:
                print("Erro: o valor deve ser maior que zero. Tente novamente.")
                continue

            return valor
        except ValueError:
            # Captura entradas como letras, símbolos ou strings vazias
            print("Erro: entrada inválida. Digite um número (ex: 45.50 ou 45,50).")


def ler_inteiro_positivo(mensagem: str) -> int:
    """Lê um número inteiro maior que zero com validação."""
    while True:
        try:
            texto = input(mensagem).strip()
            valor = int(texto)

            # Garante que há ao menos 1 pessoa para dividir a conta
            if valor <= 0:
                print("Erro: o número de pessoas deve ser pelo menos 1.")
                continue

            return valor
        except ValueError:
            # Captura números decimais (ex: 2.5) ou textos inválidos
            print("Erro: digite um número inteiro válido (ex: 1, 2, 4).")


def calcular_conta() -> None:
    """Executa o fluxo principal da calculadora de conta e gorjeta."""
    print("=== Calculadora de Conta e Gorjeta ===")

    try:
        # Solicita os dados já validados pelas funções auxiliares
        valor_conta = ler_float_positivo("Valor total da conta (R$): ", permitir_zero=False)
        porcentagem_gorjeta = ler_float_positivo("Porcentagem da gorjeta (ex: 10): ", permitir_zero=True)
        num_pessoas = ler_inteiro_positivo("Dividir por quantas pessoas? ")

        # Calcula gorjeta, total final e divisão por pessoa
        gorjeta = valor_conta * (porcentagem_gorjeta / 100)
        total_final = valor_conta + gorjeta
        por_pessoa = total_final / num_pessoas

        # Exibe o resumo formatado com duas casas decimais
        print("\n--- Resumo ---")
        print(f"Gorjeta: R$ {gorjeta:.2f}")
        print(f"Total com gorjeta: R$ {total_final:.2f}")
        print(f"Valor por pessoa: R$ {por_pessoa:.2f}")

    except ZeroDivisionError:
        # Proteção extra caso num_pessoas seja zero em alguma alteração futura
        print("Erro: não é possível dividir a conta por zero pessoas.")
    except (KeyboardInterrupt, EOFError):
        # Trata interrupção do usuário (Ctrl+C ou fim da entrada padrão) com elegância
        print("\nOperação cancelada pelo usuário.")


# Garante que o programa só rode quando executado diretamente
if __name__ == "__main__":
    calcular_conta()

```

---

### Exemplos de entrada e saída

#### 1. Execução normal (com vírgula e ponto)

**Entrada:**

```text
Valor total da conta (R$): 120,00
Porcentagem da gorjeta (ex: 10): 15
Dividir por quantas pessoas? 3

```

**Saída:**

```text
=== Calculadora de Conta e Gorjeta ===

--- Resumo ---
Gorjeta: R$ 18.00
Total com gorjeta: R$ 138.00
Valor por pessoa: R$ 46.00

```

#### 2. Gorjeta zero (sem gorjeta, apenas divisão da conta)

**Entrada:**

```text
Valor total da conta (R$): 80.00
Porcentagem da gorjeta (ex: 10): 0
Dividir por quantas pessoas? 2

```

**Saída:**

```text
=== Calculadora de Conta e Gorjeta ===

--- Resumo ---
Gorjeta: R$ 0.00
Total com gorjeta: R$ 80.00
Valor por pessoa: R$ 40.00

```

#### 3. Entradas inválidas sendo tratadas antes de encerrar

**Entrada:**

```text
Valor total da conta (R$): abc
Valor total da conta (R$): -50
Valor total da conta (R$): 100
Porcentagem da gorjeta (ex: 10): -5
Porcentagem da gorjeta (ex: 10): 10
Dividir por quantas pessoas? 0
Dividir por quantas pessoas? 2.5
Dividir por quantas pessoas? 2

```

**Saída:**

```text
=== Calculadora de Conta e Gorjeta ===
Erro: entrada inválida. Digite um número (ex: 45.50 ou 45,50).
Erro: o valor deve ser maior que zero. Tente novamente.
Erro: o valor não pode ser negativo. Tente novamente.
Erro: o número de pessoas deve ser pelo menos 1.
Erro: digite um número inteiro válido (ex: 1, 2, 4).

--- Resumo ---
Gorjeta: R$ 10.00
Total com gorjeta: R$ 110.00
Valor por pessoa: R$ 55.00

```

#### 4. Interrupção pelo usuário (`Ctrl + C`)

**Entrada:**

```text
Valor total da conta (R$): ^C

```

**Saída:**

```text
=== Calculadora de Conta e Gorjeta ===
Operação cancelada pelo usuário.

```

---

### O que mudou no tratamento de erros

* **Repetição até acertar (`while True`)**: em vez de fechar o programa no primeiro erro, ele avisa o problema e pede o campo novamente.
* **Aceitação de vírgula e ponto**: `.replace(",", ".")` evita erro quando o usuário digita valores no padrão brasileiro (ex: `120,00`).
* **Regras específicas por campo**: conta e pessoas exigem valores maiores que zero; gorjeta aceita `0` (caso não haja gorjeta), mas bloqueia números negativos.
* **Erros de sistema/interrupção**: `KeyboardInterrupt` e `EOFError` evitam *traceback* feio se o usuário cancelar a execução.
