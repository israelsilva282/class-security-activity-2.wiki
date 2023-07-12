# Algoritmos

## Hide.py

### Código

```python
import os
import cv2
import sys

HEADER_SIZE = 8

def pixel_from_size(size, width):
    """
    """
    i = size // width
    j = size % width
    return i, j

def next_pixel(i, j, width):
    """
    """
    j = j + 1
    if j == width:
        i = i + 1
        j = 0
    return i, j

def graft_byte_on_rgba(byte, pixel):
    """
    """
    shift = 6
    group = []
    for c in range(len(pixel)):
        group.append((byte >> shift) & 3)
        shift = shift - 2
    for c in range(len(pixel)):
        pixel[c] = pixel[c] & 252 | group[c]
    return pixel

if __name__ == "__main__":
    """
    """
    image = sys.argv[1]
    secret = sys.argv[2]

    # open image
    array = cv2.imread(image, cv2.IMREAD_UNCHANGED)
    idata = open(secret, "rb")

    # hide file on image array (two bits per channel in RGBA)
    height, width, channels = array.shape
    i, j = 0, HEADER_SIZE
    byte = idata.read(1)
    while byte:
        byte = byte[0]
        array[i][j] = graft_byte_on_rgba(byte, array[i][j])
        i, j = next_pixel(i, j, width)
        byte = idata.read(1)

    # split the amount of written bytes in 8 bytes
    size = (i * width + j - HEADER_SIZE)
    slices = [0] * HEADER_SIZE
    index = HEADER_SIZE - 1
    while size:
        slices[index] = size & 3
        slices[index] = slices[index] | ((size >> 2) & 3) << 2
        slices[index] = slices[index] | ((size >> 4) & 3) << 4
        slices[index] = slices[index] | ((size >> 6) & 3) << 6

        index = index - 1
        size = size >> 8

    # update the first 8 pixels as the header
    i, j = 0, 0
    index = 0
    while index < HEADER_SIZE:
        array[i][j] = graft_byte_on_rgba(slices[index], array[i][j])
        i, j = next_pixel(i, j, width)
        index = index + 1

    # write the image
    cv2.imwrite(os.path.basename(secret) + '.png', array)
```

### Explicação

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

### Código

```python
import cv2
import sys
import numpy

HEADER_SIZE = 8

def pixel_from_size(size, width):
    """
    """
    i = size // width
    j = size % width
    return i, j

def next_pixel(i, j, width):
    """
    """
    j = j + 1
    if j == width:
        i = i + 1
        j = 0
    return i, j

def merge_byte_from_pixel(pixel):
    """
    """
    r, g, b, a = pixel
    byte = ((r & 3) << 6) | ((g & 3) << 4) | ((b & 3) << 2) | (a & 3)
    return byte

if __name__ == "__main__":
    """
    """
    image = sys.argv[1]

    # open the image
    array = cv2.imread(image, cv2.IMREAD_UNCHANGED)
    height, width, channels = array.shape

    # extract the amount of bytes from the first 8 pixels
    i, j = 0, 0
    index = 0
    slices = []
    while index < HEADER_SIZE:
        slices.append(merge_byte_from_pixel(array[i][j]))
        i, j = next_pixel(i, j, width)
        index = index + 1

    # compute the size from byte slices
    size = 0
    for byte in slices:
        size = (size << 8) | byte

    # output the hidden bytes
    i, j = pixel_from_size(HEADER_SIZE, width)
    index = 0
    while index < size:
        byte = numpy.int8(merge_byte_from_pixel(array[i][j]))
        sys.stdout.buffer.write(byte)
        i, j = next_pixel(i, j, width)
        index = index + 1
```

### Explicação

Será responsável por extrair o arquivo oculto de uma imagem que foi processada pelo algoritmo “hide.py”, seguindo os seguintes passos:

1. Abre a imagem qe contém o arquivo oculto;
2. Itera sobre os primeirs 8 pixels da imagem para extrair as fatias de tamanho dos bytes ocultos;
3. Converte as fatias de tamanho em um valor único que representa o tamanho total dos bytes ocultos;
4. Calcula a posição do pixel onde os bytes ocultos começam;
5. Itera sobre os pixels a partir da posição calculada e extrai os bits ocultos dos canais de cor para reconstruiros bytes ocultos;
6. Escreve os bytes ocultos na saída padrão.

# Experimento

Utilizando uma imagem .png da logo do Labepi (Laboratório de Elementos de Processamento de Informação da UFRN), e um arquivo .txt, possuindo como conteúdo o texto “Hello World!”, conseguimos obter perfeitamente o resultado esperado.

De início foi executado o algoritmo “hide.py” da seguinte forma:

<aside>
💡 python3 [hide.py](http://hide.py/) <arquivo_destino.png> <arquivo_secreto.txt>

</aside>

Como resultado, obtivemos um arquivo.txt.png com uma frase secreta escondida, para revelar o conteúdo, utilizaremos o algoritmo “show.py” da seguinte forma:

<aside>
💡 python3 [show.py](http://show.py/) <arquivo_secreto.txt.png>

</aside>

Com isso conseguimos revelar o conteúdo oculto na imagem.