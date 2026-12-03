# Biblioteca Meia-Noite + ChapterLog — V1

Primeira fusão dos dois projetos.

## O que foi preservado

### Biblioteca Meia-Noite
- identidade visual escura e literária
- fundo da biblioteca
- catálogo e capas existentes
- organização visual em estante
- página inicial com livro em destaque
- tons vinho, marrom, creme e dourado

### ChapterLog
- livros salvos no navegador
- adicionar / editar / excluir
- status: Lendo, Lido, Quero ler
- progresso por páginas
- avaliação
- meta anual
- busca e filtro
- favoritos
- coleções por gênero
- anotações
- estatísticas

## O que foi removido

- quiz.html.html
- menu de quizzes

A ideia é que a Biblioteca Meia-Noite seja a biblioteca principal e o ChapterLog seja a camada de acompanhamento da leitura.

## Como executar

Abra `index.html` no navegador.

Os dados adicionados/alterados ficam salvos no `localStorage` do navegador.

## Próxima etapa

Adicionar uma página de detalhes mais completa e, depois, construir o leitor.


## V2 — ajustes visuais e estado inicial

- Paleta restaurada para a identidade da Biblioteca Meia-Noite: fundo marrom escuro, vinho, dourado e creme.
- Notas exibidas como pequenos post-its.
- Catálogo inicial começa limpo: todos os livros em “Quero ler”, sem progresso, avaliação, favoritos ou anotações.
- V2 usa uma nova chave de armazenamento local, portanto não reaproveita os dados de teste da V1.
