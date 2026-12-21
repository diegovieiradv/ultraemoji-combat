# Ultra Emoji Combat

Exercício de orientação a objetos em Java que simula uma luta fictícia no terminal. O programa mostra os participantes e sorteia vitória de um deles ou empate. Não é um jogo de ação: não há controles, rounds jogáveis, interface gráfica ou armazenamento.

## Como funciona

- [`Lutador`](src/Lutador.java) guarda os dados e as estatísticas de cada participante. A categoria é calculada pelo peso, com faixas leve, média e pesada no código.
- [`Luta`](src/Luta.java) compara as categorias e impede que um lutador seja colocado contra si mesmo. Para o confronto aprovado, o resultado aleatório atualiza vitórias, derrotas ou empates.
- [`Main`](src/Main.java) cria seis participantes de exemplo e simula o confronto entre Pretty Boy e Putscript. Não há cadastro interativo.

## Como executar

Com um JDK instalado, rode na raiz:

```bash
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

A saída apresenta os dois lutadores e o resultado. Como o sorteio usa `java.util.Random`, o resultado pode mudar a cada execução.
