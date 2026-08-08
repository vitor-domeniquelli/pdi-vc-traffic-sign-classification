[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vitor-domeniquelli/pdi-vc-traffic-sign-classification/blob/main/Projeto_de_PDI_VC.ipynb)

# Detecção e classificação de placas de trânsito

Projeto da disciplina de **Processamento de Imagem e Visão Computacional** — Mestrado em Computação Aplicada, UFABC.

O sistema localiza placas circulares de regulamentação em uma imagem e as classifica entre 6 categorias. A detecção é feita por técnicas de processamento de imagem e a classificação por redes treinadas sobre um dataset sintetizado a partir de 6 imagens de referência.

O problema vem de uma aplicação real: um robô móvel com câmera embarcada precisa reconhecer placas para decidir para onde virar.

## Pipeline

**Treino (offline)** — augmentation geométrico e fotométrico das 6 referências → dataset de 2400 imagens 80×80 → três arquiteturas (MLP, CNN sem pooling, CNN com pooling).

**Inferência (online)** — escala de cinza → filtro de mediana → transformada de Hough para círculos → recorte com margem → limiar de Otsu e máscara circular → classificação.

O enquadramento das referências corresponde ao do recorte produzido pela Hough, o que mantém treino e inferência na mesma escala. O notebook exibe as duas lado a lado para conferência.

## Classes

Placas circulares de regulamentação: sentido obrigatório à frente, à esquerda e à direita, mais as três versões de proibição correspondentes.

## Como executar

Clique no badge acima. O notebook baixa sozinho as imagens de referência e o vídeo de teste deste repositório — não é preciso enviar nenhum arquivo. Execução completa em cerca de 5 minutos com GPU, 15 em CPU.

Para rodar localmente: Python 3.11, com `opencv-python`, `tensorflow`, `scikit-learn`, `pandas` e `matplotlib`.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `Projeto_de_PDI_VC.ipynb` | notebook completo, com as saídas já executadas |
| `PL1.png` … `PL6.png` | imagens de referência das 6 placas |
| `Video Teste Placas - RoboCar 2025.mp4` | vídeo para o teste do pipeline quadro a quadro |

## Organização do notebook

1. Criação do dataset por augmentation, com visualização de cada transformação isolada
2. Separação estratificada em treino, validação e teste
3. Treinamento e comparação das três arquiteturas
4. Pipeline de processamento de imagem, etapa por etapa
5. Testes do classificador isolado e do sistema completo
6. Discussão, limitações e trabalhos futuros

As métricas quantitativas — relatório de classificação, matrizes de confusão, taxa de detecção e tempos por etapa do pipeline — estão nas Seções 3.5 e 5.

## Limitações conhecidas

O dataset deriva de 6 imagens, então as métricas medem robustez ao augmentation e não generalização para fotos reais. As cenas de teste são sintéticas, com fundo liso e sem objetos circulares concorrentes. A rede não tem classe "nenhuma placa", de modo que qualquer círculo falso detectado vira uma classificação espúria. A detecção depende inteiramente da forma circular.

## Autor

Vitor Domeniquelli Chagas — Mestrando em Computação Aplicada, UFABC.
