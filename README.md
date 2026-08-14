# 🌳 Analisador Sintático — GambiLang

> Implementação de um Analisador Sintático LL(1) para a linguagem de programação **GambiLang**, dando continuidade ao [Analisador Léxico](https://github.com/yVinicin/Analisador-Lexico---GambiLang) desenvolvido anteriormente.

![Badge Language](https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white)
![Badge Topic](https://img.shields.io/badge/Topic-Compiladores-orange)
![Badge Academic](https://img.shields.io/badge/Type-Academic%20Project-blue)

## 📖 Sobre o Projeto

Este repositório contém a segunda etapa do desenvolvimento de um compilador para a linguagem **GambiLang**: o **Analisador Sintático**.

A partir dos tokens gerados pelo analisador léxico, este módulo verifica se a sequência de tokens do código-fonte (`.gambi`) respeita a gramática formal da linguagem, construída como uma **gramática LL(1)** — ou seja, sem ambiguidade e analisável com apenas 1 token de lookahead, usando análise preditiva descendente (recursive descent / parsing tabela LL(1)).

A definição completa da gramática está disponível em [`gramatica.txt`](./gramatica.txt) e detalhada formalmente em `Gramática_da_GambiLang_LL(1).pdf`.

## 📐 Gramática da Linguagem

A GambiLang suporta declarações tipadas, atribuições, estruturas de controle (`if/else`, `while`, `for`), leitura/escrita (`read`/`print`) e expressões aritméticas, relacionais e lógicas com precedência de operadores bem definida. Um trecho da gramática:

```ebnf
<programa> ::= <lista_comandos>
<comando> ::= <declaracao> ";" | <atribuicao> ";" | <comando_if> | <comando_while> | <comando_for> | <comando_print> ";" | <comando_read> ";"
<tipo> ::= "int" | "real" | "bool" | "str"
<comando_if> ::= "if" "(" <expressao_logica> ")" <bloco> <comando_else>
<comando_while> ::= "while" "(" <expressao_logica> ")" <bloco>
<comando_for> ::= "for" "(" ID "," <expressao_aritmetica> ".." <expressao_aritmetica> <passo_for> ")" <bloco>
```

A gramática completa (incluindo precedência de operadores aritméticos, relacionais e lógicos) está em [`gramatica.txt`](./gramatica.txt).

## 📂 Estrutura do Projeto

```bash
Analisador-Sintatico---GambiLang/
├── src/                                       # Código-fonte do analisador sintático (Python)
├── testes/                                    # Arquivos de teste (.gb) para validar o parser
├── gramatica.txt                              # Gramática LL(1) da GambiLang em EBNF
├── Gramática_da_GambiLang_LL(1).pdf           # Documentação formal da gramática
├── trabalho_parte2.pdf                        # Enunciado/especificação da 2ª parte do trabalho
└── README.md                                  # Esta documentação
```

## 🚀 Como Executar

**Pré-requisito:** Python 3 instalado.

1.  **Clone o repositório:**
```bash
    git clone https://github.com/yVinicin/Analisador-Sintatico---GambiLang.git
    cd Analisador-Sintatico---GambiLang
```

2.  **Execute o analisador sintático** passando um arquivo-fonte em GambiLang (`.gb`) como argumento:
```bash
    python3 sintatico.py <nome_arquivo>
```

**Exemplo:**
```bash
    python3 sintatico.py testes/entrada.gambi
```

    *(Ajuste o caminho/nome do script conforme o conteúdo real da pasta `src/`, caso seja diferente.)*

### 📤 Saída

O analisador percorre a sequência de tokens e reporta:

* **Sucesso**, caso o código-fonte esteja sintaticamente correto segundo a gramática LL(1);
* **Erros sintáticos**, indicando o token inesperado e sua posição, caso a estrutura do código viole alguma regra da gramática.

## 🧩 Sobre a GambiLang

A GambiLang é a linguagem de programação criada como parte deste trabalho acadêmico. Este analisador sintático é a segunda etapa do compilador, construída sobre o analisador léxico desenvolvido previamente.
