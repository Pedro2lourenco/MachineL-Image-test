# Classificador de Imagens com TensorFlow e Keras

Este projeto contém um script desenvolvido em Python (via Jupyter Notebook) para construir, treinar e testar uma Rede Neural Convolucional (CNN). O objetivo do modelo é realizar a classificação binária de imagens, ou seja, aprender a diferenciar entre duas categorias distintas.

## Tecnologias Utilizadas

* Python
* TensorFlow / Keras
* NumPy

## Estrutura do Código

O código está dividido em quatro etapas principais:

### 1. Preparação dos Dados
Utiliza a classe `ImageDataGenerator` para processar e carregar as imagens do disco em lotes (batches) de 32 imagens. O gerador também realiza a normalização das imagens, reescalando os valores dos pixels de 0-255 para 0-1, o que otimiza o aprendizado da rede. Todas as imagens são redimensionadas para o formato padrão de 150x150 pixels.

### 2. Arquitetura do Modelo
O modelo é construído usando a API `Sequential` do Keras e é composto por:
* **Camadas Convolucionais (Conv2D):** Responsáveis por extrair características e identificar padrões nas imagens (usando 32 e 64 filtros).
* **Camadas de Pooling (MaxPooling2D):** Reduzem a dimensionalidade das características, tornando o processamento mais eficiente e prevenindo o overfitting.
* **Flatten:** Converte as matrizes bidimensionais resultantes em um vetor unidimensional.
* **Camadas Densas (Dense):** Uma camada oculta de 128 neurônios (ativação ReLU) para interpretação final dos dados, seguida por uma camada de saída de 1 neurônio (ativação Sigmoid), adequada para retornar a probabilidade de classificação binária.

### 3. Compilação e Treinamento
O modelo é compilado com o otimizador `adam` e a função de perda `binary_crossentropy`, que é a métrica matemática padrão para problemas de duas classes. O treinamento é configurado para ser executado em 5 épocas, utilizando os dados de treino para aprendizado e os dados de teste para validação ao fim de cada época.

### 4. Teste e Predição
O script inclui um bloco final para testar uma imagem avulsa (`foto.jpg`). A imagem passa pelo mesmo pré-processamento exigido pelo modelo (redimensionamento, normalização e expansão de dimensão) e recebe uma predição indicando a qual classe ela tem maior probabilidade de pertencer.

## Requisito de Organização de Diretórios

Para que o script funcione e consiga carregar os dados no momento do treinamento, as imagens devem estar obrigatoriamente organizadas em subpastas dentro das pastas raízes definidas no código (`treino` e `test`). O nome da subpasta será interpretado como a classe da imagem.

Exemplo de estrutura esperada:
/treino
  /classe_A
  /classe_B
/test
  /classe_A
  /classe_B