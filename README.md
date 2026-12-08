# Família Batuta

A árvore genealógica da família Silva e Bezerra, de Anadia-AL a Boa Vista-RR.

**No ar:** https://maycoss.github.io/batuta/

## O que tem aqui

Páginas prontas, sem programa nenhum rodando: a home com a árvore, o índice de
nomes e uma ficha para cada uma das 407 pessoas.

A árvore é um diagrama centrado numa pessoa: quem veio antes sobe (até três
gerações, no formato de pedigree) e quem veio depois desce. O cônjuge fica na
MESMA fileira, ligado por uma barra de união — cônjuge não é geração —, e os
filhos de cada união descem de quem os teve. Clicar em qualquer cartão põe
aquela pessoa no meio, e é assim que se anda pelas 407 sem precisar de uma tela
do tamanho da parede.

## Privacidade

De quem está vivo, estas páginas mostram **apenas nome, parentesco e foto**. Data de
nascimento, lugar, ofício e notas não são publicados — não estão escondidos
por CSS, simplesmente não existem nos arquivos. Quem já faleceu tem ficha
completa: é história da família.

**Fotos:** desde 17/10/2026 a família decidiu publicar foto de vivos e de
falecidos (213 rostos, 618 imagens). Do resto, quem está vivo continua só com
nome e parentesco. As imagens foram regravadas como JPEG, o que apaga o EXIF — foto de
celular costuma carregar a coordenada de onde foi tirada.

O arquivo `arvore.json`, que traz a árvore inteira sem essa máscara, **não pode
entrar neste repositório**. Ele fica na fonte, fora da internet.

## Como se atualiza

A árvore oficial vive no MyHeritage. De lá sai o GEDCOM, que vira `arvore.json`,
que gera estas páginas. Quem tiver correção a fazer, ou foto de quem já se foi,
escreve para a família — o endereço está no rodapé de toda página.

> Atenção a quem for corrigir estas páginas: elas são geradas (GEDCOM →
> arvore.json → páginas) e o gerador não vive neste repositório. Correção
> feita direto no HTML gerado some na próxima regeneração — replique a
> correção no gerador também. Contagem oficial: 407 pessoas (401 com nome
> registrado + 6 sem nome registrado, identificadas pelo parentesco no índice).
>
> O rodapé de todas as páginas traz "Última atualização: 8 de dezembro de
> 2026" — a data precisa ser atualizada a cada regeneração do site. O ideal é
> o gerador escrever a data corrente automaticamente ao gerar as páginas.
