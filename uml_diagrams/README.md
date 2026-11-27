# UML Worky (atualizado 27/11/2026)

Fonte: arquivos `.wsd` (PlantUML). Imagens geradas em `png/`.

## Diagramas

| # | Arquivo | Imagem |
| :--- | :--- | :--- |
| 1 | Casos de uso | ![casos](png/1_casos_de_uso.png) |
| 2 | Atividades | ![atividades](png/2_atividades.png) |
| 3 | Sequência | ![sequencia](png/3_sequencia.png) |
| 4 | Navegação | ![navegacao](png/4_navegacao.png) |
| 5 | Arquitetura | ![arquitetura](png/5_arquitetura.png) |
| 6 | Componentes | ![componentes](png/6_componentes.png) |
| 7 | ER | ![er](png/7_entidade_relacionamento.png) |
| 8 | Classes backend | ![classes](png/8_classes_backend.png) |
| 9 | Estados /carreira | ![estados](png/9_estados_analise_carreira.png) |
| 10 | Mapa mental | ![mapa](png/10_mapa_mental_produto.png) |

## Regenerar PNG

```bash
cd uml_diagrams
java -jar plantuml.jar -tpng -o png *.wsd
```
