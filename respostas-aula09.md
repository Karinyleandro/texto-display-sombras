*Registre: por que a primeira abreviação removeu o itálico? A aparência em negrito ou itálico, sozinha, não acrescenta a semântica de <strong> ou <em> ao HTML.*

resposta= Porque a propriedade font redefine várias características da fonte, incluindo o estilo, e acabou substituindo o itálico anterior.

*Registre: qual diferença você observou entre preservar espaços com white-space e permitir a quebra dessa sequência com overflow-wrap?*

resposta=  white-space preserva os espaços e as quebras de linha do texto, enquanto overflow-wrap permite quebrar palavras muito longas para evitar que ultrapassem o espaço disponível.


*QUESTÕES DA AULA:*

*Que valores de font-family, font-size e line-height o parágrafo .resumo herda nesta prática? Como o tamanho próprio de .apresentacao afeta o cálculo de sua altura de linha?*

r= O .resumo herda Arial, tamanho de 1rem e altura de linha 1.6 do body. Já .apresentacao possui tamanho próprio de 1.125rem, aumentando a altura ocupada pelo texto.

*Por que a abreviação font pode remover um itálico anterior?*

r= Porque font redefine várias propriedades da fonte, inclusive font-style, podendo substituir o itálico por normal.

*Qual a diferença entre white-space, overflow-wrap e text-overflow? Cite a amostra em que aplicou cada uma.*

r= white-space controla os espaços e as quebras de linha (.mensagem-pre); overflow-wrap permite quebrar palavras muito longas (.codigo-longo); text-overflow indica quando um texto foi cortado, usando reticências (.titulo-curto).

*O que mudou entre inline, block e inline-block nas dimensões das três amostras? Qual a diferença entre display: none e visibility: hidden?*

r = inline ocupa apenas o espaço do conteúdo; block ocupa toda a largura disponível; inline-block permite definir largura e altura. display: none remove o elemento do espaço da página, enquanto visibility: hidden apenas o esconde, mantendo seu espaço.

*Escolha sua sombra de cartão e identifique deslocamentos, desfoque, propagação e cor. Por que essa sombra não substitui a margem nem o foco de teclado?*

r = Escolhi 0 4px 12px 0 rgb(23 40 59 / 18%). Possui deslocamento horizontal de 0, vertical de 4px, desfoque de 12px, propagação de 0 e cor azul-escura com 18% de opacidade. A sombra é apenas visual, não cria espaço entre elementos nem indica o foco de teclado.