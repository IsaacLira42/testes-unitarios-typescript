# Testes Unitários com TypeScript e Jest

Projeto simples criado para **treinar testes unitários em TypeScript**, usando **Jest**.
Este foi meu **primeiro contato prático** com testes unitários no ecossistema TypeScript.

A ideia é implementar funções pequenas e cobri-las com testes básicos, focando em:

* Entender a estrutura de testes
* Aprender a usar o Jest
* Praticar escrita de testes unitários simples e legíveis

## Tecnologias usadas

* TypeScript
* Jest
* ts-jest
* Node.js

## Estrutura do projeto

```
src/
 ├── sum.ts
 ├── sum.test.ts
 ├── quadrado.ts
 ├── quadrado.test.ts
 ├── ordenar.ts
 ├── ordenar.test.ts
 ├── concatenarArray.ts
 ├── concatenarArray.test.ts
 ├── extraiPares.ts
 ├── extraiPares.test.ts
 └── intefacesEmComum.ts
    intefacesEmComum.test.ts
```

Cada arquivo `.ts` possui um arquivo `.test.ts` correspondente, contendo os testes unitários da função.

## Exemplo

Função:

```ts
export const concatenarArray = (arrayInicial: string[]) =>
  arrayInicial.join(" ");
```

Teste:

```ts
import { concatenarArray } from "./concatenarArray";

test('concatenarArray ["Arrays", "com", "TypeScript"] deve retornar "Arrays com TypeScript"', () => {
    const arrayTeste = ["Arrays", "com", "TypeScript"];
    const respostaEsperada = "Arrays com TypeScript";

    expect(concatenarArray(arrayTeste)).toBe(respostaEsperada);
});
```

## Como rodar os testes

1. Instale as dependências:

```bash
npm install
```

2. Execute os testes:

```bash
npm test
```

## Objetivo do projeto

Este projeto **não tem foco em complexidade**, mas sim em aprendizado.
Ele serve como base para:

* Entender testes unitários
* Ganhar confiança com Jest
* Criar o hábito de testar código desde o início