# Respostas da Atividade 2 sobre CSS

# Registros

## Passo 2
Pois ela não definia as regras de forma em que é exigido nesse formato por extenso, caso uma regra não seja definida, ela não ocorrerá. A aparencia de negrito ou italico não mudam a semantica do HTML pois são apenas indicadores visuais aplicados via CSS.

## Passo 6
Um permite a preservação do conteúdo selecionado dentro de um uma área delimitada por outras regras (overflow-wrap). Já o outro permite a visualização do texto assim como está escrito no HTML, seja ele com quebra de linhas, espaços etc.

## Passo 8
inline: Sim, estão na mesma linha. Sim eles são dimensionados.
block: Sim, inicia uma nova linha. 

## Passo 9
Usuaria display: none, pois não deixa lacunas na pagina

# Desafios de Aplicação

## 1 Hierarquia
Não foi necessario reescrever font pois foi feito apenas uma alteração na regra já existente.

## 4 Etiqueta
Um preserva o conteudo a ser lido, quebrando o em linhas diferentes para leitura, o outro corta o texto por meio das reticencias.

# Revisão e entrega

## 1
Ele herda as propriedades de html e body.

## 2
Devido a ter maior prioridade

## 3
white-space: admninistra espaços em branco e se o texto quebra linha

overflow-wrap: permite quebrar palavras muito longas em varias linhas

text-overflow: define como o texto cortado será mostrado (por meio de elipses etc)

## 4
inline: busca deixar os elementos na mesma linha

inline-block: deixa os elementos na mesma linha apenas se tiver espaço, quebrando a linha caso falte

text-overflow: define como o texto cortado é visualizado

## 5
deslocamento 0, 0 para direções vertical e horizontal respectivamente. desfoque 40% e propagação de 16px. Esse efeito não pode substituir a margem pois é meramente ilustrativo, tendo origem no CSS, já o foco do teclado não pode ser substituido por ele pois ele não dá destaque suficiente ao elemento selecionado, o qual é o principal intuito da seleção do Tab.