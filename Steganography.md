# Steganography

# Introdução

Esteganografia é uma técnica de comunicação que envolve ocultar informações dentro de outros dados, como imagens, áudios, vídeos ou textos, de forma que passe despercebido por observadores não autorizados. Existem várias técnicas e abordagens diferentes, como a **substituição de bits**, ********************************************************modificação de propriedades********************************************************, **************************************uso de espaços vazios**************************************, etc.

O objetivo deste relatório será demonstrar experimentos com algoritmos que utilizem a técnica de substituição de bits em pixels de uma imagem.

# Algoritmos

## Hide.py

Este algoritmo será responsável por ocultar um arquivo dentro de uma imagem, seguindo os seguintes passos:

1. Abre a imagem e o arquivo que será ocultado;
2. Lê os bytes do arquivo e itera sobre eles;
3. Cada byte lido terá uma sequência de 2 bits para cada canal de cor (vermelho, verde, azul e alfa) de um pixel de imagem;
4. Os bits mais significativos são atribuídos ao canal vermelho, os próximos dois bits ao canal verde, os próximos dois ao canal azul e, por final, os menos significativos irão para o canal verde;
5. O algoritmo irá atualizar os valores dos canais de cor do pixel da imagem com os bits ocultos do byte;
6. Mode para o próximo pixel na imagem até que todos os bytes do arquivo tenham sido ocultados;
7. Calcula o tamanho dos bytes ocultos e divide esse valor em 8 fatias de 2 bits cada;
8. Os primeiros 8 pixels da imagem são atualizados com os bits das fatias de tamanho;
9. Salva a imagem modificada com o arquivo oculto.

## Show.py

Será responsável por extrair o arquivo oculto de uma imagem que foi processada pelo algoritmo “hide.py”, seguindo os seguintes passos:

1. Abre a imagem qe contém o arquivo oculto;
2. Itera sobre os primeirs 8 pixels da imagem para extrair as fatias de tamanho dos bytes ocultos;
3. Converte as fatias de tamanho em um valor único que representa o tamanho total dos bytes ocultos;
4. Calcula a posição do pixel onde os bytes ocultos começam;
5. Itera sobre os pixels a partir da posição calculada e extrai os bits ocultos dos canais de cor para reconstruiros bytes ocultos;
6. Escreve os bytes ocultos na saída padrão.

# Experimento

Utilizando uma imagem .png da logo do Labepi (Laboratório de Elementos de Processamento de Informação da UFRN), e um arquivo .txt, possuindo como conteúdo o texto “Hello World!”, conseguimos obter perfeitamente o resultado esperado.

De início foi utilizado o algoritmo “hide.py”