# ☕ Atividades de Java — Programação Orientada a Objetos

Repositório com a resolução das 13 atividades de POO em Java.

## Estrutura

```
src/
├── atividade01/  ContaBancaria, Main
├── atividade02/  Aluno (cadastro), Main
├── atividade03/  Carro, Main
├── atividade04/  Produto (valor de estoque), Main
├── atividade05/  Celular, Main
├── atividade06/  Cachorro, Main
├── atividade07/  Aluno (notas), Main
├── atividade08/  Lampada, Main
├── atividade09/  Livro, Main
├── atividade10/  Calculadora, Main
├── atividade11/  Televisao, Main
├── atividade12/  Produto (controle de estoque), Main
└── atividade13/  ArCondicionado, Main
```

Cada atividade fica em um pacote próprio, com a classe pedida e uma classe `Main` para testar.

## Como executar

No IntelliJ, abra a pasta do projeto, marque `src` como *Sources Root* e rode o `Main` de cada pacote.

Pelo terminal (exemplo da atividade 1):

```bash
javac -d out src/atividade01/*.java
java -cp out atividade01.Main
```

## Enviar para o GitHub

```bash
git init
git add .
git commit -m "Atividades de POO em Java"
git branch -M main
git remote add origin <URL_DO_REPOSITORIO>
git push -u origin main
```
