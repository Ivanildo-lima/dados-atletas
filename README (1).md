# Sistema de Avaliação de Atletas -- Classe Atleta (JavaScript)

Este projeto implementa uma aplicação em **JavaScript** para avaliação
de atletas em uma competição.\
O sistema utiliza uma **classe Atleta** para organizar informações e
cálculos como **categoria**, **IMC** e **média válida das notas**.

------------------------------------------------------------------------

## 📌 Funcionalidades

A classe **Atleta** oferece:

### 🏷️ **Atributos**

-   `nome`
-   `idade`
-   `peso`
-   `altura`
-   `notas` (array com 5 notas)

### 🧠 **Métodos**

-   `calculaCategoria()` -- determina a categoria do atleta\
-   `calculaIMC()` -- calcula o IMC\
-   `calculaMediaValida()` -- calcula a média descartando maior e menor
    nota\
-   Métodos de acesso:
    -   `obtemNomeAtleta()`
    -   `obtemIdadeAtleta()`
    -   `obtemPesoAtleta()`
    -   `obtemAlturaAtleta()`
    -   `obtemNotasAtleta()`
    -   `obtemCategoria()`
    -   `obtemIMC()`
    -   `obtemMediaValida()`

------------------------------------------------------------------------

## 📚 Regras Utilizadas

### 🎯 **1. Categoria**

  Categoria       Idade
  --------------- ---------------
  Infantil        9--11 anos
  Juvenil         12--13 anos
  Intermediário   14--15 anos
  Adulto          16--30 anos
  Sem Categoria   Outras idades

------------------------------------------------------------------------

### ⚖️ **2. IMC**

Fórmula:

    IMC = peso / (altura * altura)

------------------------------------------------------------------------

### 🧮 **3. Média válida**

Segue o método do Projeto anterior:

1.  Ordena as notas (`sort`)
2.  Remove menor e maior nota (`slice(1,4)`)
3.  Calcula a média das 3 notas do meio

------------------------------------------------------------------------

## 🖥️ Exemplo de Uso

``` javascript
const atleta = new Atleta(
  "Cesar Abascal",
  30,
  80,
  1.70,
  [10, 9.34, 8.42, 10, 7.88]
);
```

------------------------------------------------------------------------

## 📤 Exemplo de Saída

    Nome: Cesar Abascal
    Idade: 30
    Peso: 80
    Altura: 1.7
    Notas: 10,9.34,8.42,10,7.88
    Categoria: Adulto
    IMC: 27.68166089965398
    Média válida: 9.25333333

------------------------------------------------------------------------

## 📎 Código Completo

``` javascript
class Atleta {
  constructor(nome, idade, peso, altura, notas) {
    this.nome = nome;
    this.idade = idade;
    this.peso = peso;
    this.altura = altura;
    this.notas = notas;
  }

  calculaCategoria() {
    if (this.idade >= 9 && this.idade <= 11) return "Infantil";
    if (this.idade == 12 || this.idade == 13) return "Juvenil";
    if (this.idade == 14 || this.idade == 15) return "Intermediário";
    if (this.idade >= 16 && this.idade <= 30) return "Adulto";
    return "Sem categoria";
  }

  calculaIMC() {
    return this.peso / (this.altura * this.altura);
  }

  calculaMediaValida() {
    let notasOrdenadas = [...this.notas].sort((a, b) => a - b);
    let notasComputadas = notasOrdenadas.slice(1, 4);

    let soma = 0;
    notasComputadas.forEach(n => soma += n);

    return soma / notasComputadas.length;
  }

  obtemNomeAtleta() { return this.nome; }
  obtemIdadeAtleta() { return this.idade; }
  obtemPesoAtleta() { return this.peso; }
  obtemAlturaAtleta() { return this.altura; }
  obtemNotasAtleta() { return this.notas; }
  obtemCategoria() { return this.calculaCategoria(); }
  obtemIMC() { return this.calculaIMC(); }
  obtemMediaValida() { return this.calculaMediaValida(); }
}
```

------------------------------------------------------------------------

## 🚀 Como Executar

1.  Crie um arquivo `index.js`
2.  Cole o código da classe e o exemplo
3.  Execute com Node.js:

``` bash
node index.js
```

------------------------------------------------------------------------

## 📄 Licença

Projeto livre para uso, estudo e personalização.
