# EP1 — NN × CNN em classificação de imagens

Experimentos do EP1 de Deep Learning: comparação entre uma rede densa (NN/MLP) e uma CNN com o mesmo número de parâmetros (~106 mil) em MNIST e CIFAR-10, com explorações de corrupções de imagem, poucos dados, desbalanceamento, hiperparâmetros e arquitetura.

## Conteúdo
- `EP1_NN_vs_CNN_Colab_executado.ipynb` — notebook completo, já executado (Google Colab, GPU A100), com as saídas.
- `resultados/resultados_ep1.csv` — todas as execuções (acurácia, MACs, épocas até convergir, tempos etc.).
- `resultados/figs/` — figuras geradas pelo notebook.

## Como executar
Abra o notebook no Google Colab com GPU e execute todas as células. Para um teste rápido, ative `MODO_RAPIDO` na célula de configuração (CFG).

## Resultados principais (3 sementes)
| Dataset | Modelo | Parâmetros | MACs/img | Acc. teste (%) |
|---|---|---|---|---|
| MNIST | NN | 105.802 | 105.560 | 97,81 ± 0,02 |
| MNIST | CNN | 105.866 | 1.117.056 | 98,96 ± 0,09 |
| CIFAR-10 | NN | 121.807 | 121.719 | 49,30 ± 0,25 |
| CIFAR-10 | CNN | 122.570 | 8.028.800 | 73,98 ± 0,52 |

MACs = *multiply–accumulate*, multiplicações-somas necessárias para classificar uma imagem.
