# 📋 Grupos — Separação de Pessoas por Gênero com Java Streams

## 📝 Descrição

Programa em Java que lê uma lista de pessoas no formato `Nome,Sexo` via console e utiliza **Streams** e **Lambdas** para separar e exibir homens e mulheres em grupos distintos.

---

## 🎯 Objetivo

- Ler entradas no formato `Nome,Sexo` (separados por vírgula)
- Armazenar as pessoas em uma lista usando `ArrayList`
- Utilizar **Java Streams** com **expressões Lambda** para filtrar por gênero
- Exibir os grupos separados no console

---

## 🚀 Como Usar

### Pré-requisitos

- Java JDK 8 ou superior

### Compilar e executar

```bash
javac Grupos.java
java br.com.ggutierrez.Grupos
```

### Formato de entrada

Digite cada pessoa no formato abaixo e pressione **Enter**:

```
Nome,Sexo
```

| Campo | Valores aceitos |
|-------|----------------|
| Nome  | Qualquer texto |
| Sexo  | `M` ou `F` (maiúsculo ou minúsculo) |

Para finalizar a entrada, digite:
```
sair
```

### Exemplo de uso

```
Digite as pessoas no formato 'Nome,Sexo' (ou 'sair' para finalizar)
Carlos,M
Ana,F
Roberto,M
Fernanda, F
Lucas,M
Julia,f
sair

***** Homens *****
Carlos
Roberto
Lucas

***** Mulheres *****
Ana
Fernanda
Julia
```

---

## 🧠 Conceitos Utilizados

### Split com vírgula
A entrada é separada usando `split(",")`, que divide a string em um array com `[Nome, Sexo]`.

### Trim para espaços extras
O `.trim()` remove espaços acidentais ao redor dos valores, garantindo que `"Ana, F"` seja lido corretamente como `"Ana"` e `"F"`.

### Streams e Lambdas
```java
List<String> mulheres = pessoas.stream()
    .filter(p -> p.split(",")[1].equalsIgnoreCase("F"))  // filtra pelo gênero
    .map(p -> p.split(",")[0])                           // extrai só o nome
    .collect(Collectors.toList());                       // converte para lista
```

| Operação | Descrição |
|----------|-----------|
| `.stream()` | Cria um stream a partir da lista |
| `.filter()` | Filtra apenas os elementos que atendem à condição |
| `.map()` | Transforma cada elemento (extrai o nome) |
| `.collect()` | Coleta os resultados em uma nova lista |
| `.forEach()` | Itera e imprime cada elemento com lambda |

---

## 📁 Estrutura do Projeto

```
src/
└── br/
    └── com/
        └── ggutierrez/
            └── Main.java
```

---

## ⚠️ Validações

- Entradas com formato inválido (sem vírgula ou campos a mais) são rejeitadas com aviso
- Espaços extras ao redor da vírgula são removidos automaticamente com `.trim()`
- O gênero aceita tanto maiúsculo quanto minúsculo (`M`, `m`, `F`, `f`)