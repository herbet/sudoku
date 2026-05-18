# Sudoku da Criancada

Um mini projeto web de Sudoku 4x4 infantil, feito em uma unica pagina com HTML, CSS e JavaScript puro.

A proposta e ensinar as regras do Sudoku de forma visual e divertida, com modo de aprendizado, explicacoes passo a passo e jogo com niveis de dificuldade.

## Funcionalidades

- Aba Aprender com introducao ao Sudoku e destaque visual de linhas, colunas e caixinhas.
- Aba As Regras com explicacao simples das 3 regras principais.
- Exemplo passo a passo para resolver um puzzle 4x4.
- Aba Jogar com:
- Niveis Facil, Medio e Dificil.
- Grade interativa 4x4.
- Teclado numerico (1 a 4 + limpar).
- Contador de erros e vitorias.
- Sistema de estrelas por desempenho.
- Overlay de vitoria com confete.
- Layout responsivo para desktop e telas pequenas.

## Estrutura do projeto

- index.html: aplicacao completa (markup, estilos e logica).

## Como executar

Como e um projeto estatico, basta abrir o arquivo no navegador:

1. Abra o arquivo index.html diretamente no navegador.

Opcionalmente, rode um servidor local (recomendado):

```bash
python3 -m http.server 8000
```

Depois acesse:

- http://localhost:8000

## Regras do jogo (4x4)

Use os numeros 1, 2, 3 e 4 sem repetir em:

- cada linha;
- cada coluna;
- cada caixinha 2x2.

## Tecnologias

- HTML5
- CSS3
- JavaScript (vanilla)
- Google Fonts (Fredoka One e Nunito)

## Melhorias futuras (sugestoes)

- Gerador automatico de novos puzzles.
- Validacao por regras (alem da comparacao com solucao).
- Modo com dicas progressivas.
- Persistencia de progresso (localStorage).
- Modo 9x9 para avancar de nivel.
