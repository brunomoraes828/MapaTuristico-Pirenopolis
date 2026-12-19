# Mapa Turístico de Pirenópolis (GO)

WebGIS interativo com os principais atrativos de Pirenópolis: cachoeiras, mirantes, picos, patrimônio histórico, igrejas, trilhas e a Festa do Divino (Cavalhadas).

**Acesse o mapa:** https://brunomoraes828.github.io/Piren-polis-Mapa-Tur-stico-/

> Projeto independente de estudo e portfólio. Não é um site oficial da Prefeitura.

## O que o mapa faz

- **Filtros por tema:** Cachoeiras, Mirantes e picos, Cultura, Trilhas e Cavalhadas.
- **Busca** por atrativos, trilhas, rios e estradas, com zoom direto no resultado.
- **Legenda interativa:** liga e desliga cada tipo de ponto e cada camada (estradas, trilhas, Centro Histórico, APA, Parque, rios e limite municipal).
- **O que tem perto de mim?** Usa a localização do aparelho para listar os atrativos num raio de 1, 5 ou 10 km, com tempo estimado a pé, de bicicleta, de moto ou de carro. A rota real abre no Google Maps.
- **Três mapas de fundo:** Ilustrado, Ruas e Satélite.
- **Funciona no celular**, e a localização do usuário não é enviada nem guardada.

## Como foi feito

1. **Dados no QGIS.** Atrativos, patrimônio e trilhas com revisão manual; hidrografia e estradas extraídas do OpenStreetMap com o plugin QuickOSM e recortadas pelo limite do município.
2. **Tratamento das estradas.** Remoção de trilhas, pontes e trechos duplicados, padronização dos nomes, junção dos trechos por estrada e remoção de pedaços soltos (de 149 trechos para 28 estradas).
3. **Exportação com qgis2web** (Leaflet).
4. **Interface própria** em HTML, CSS e JavaScript, desenvolvida com auxílio de IA: ícones ilustrados em SVG, legenda em blocos, filtros, busca, janela de ajuda e créditos.
5. **Publicação no GitHub Pages.**

## Ferramentas

QGIS · QuickOSM · qgis2web · Leaflet · HTML/CSS/JavaScript · GitHub Pages

## Fontes dos dados

| Camada | Fonte |
|---|---|
| Atrativos naturais, patrimônio, apoio ao turista, trilhas | OpenStreetMap, com revisão manual |
| Hidrografia e estradas | OpenStreetMap |
| Centro Histórico | Prefeitura de Pirenópolis (Anexo II) |
| APA da Serra dos Pirineus e Parque Estadual dos Pireneus | SIGA-GO / SEMAD |
| Limite municipal | IBGE |
| Mapa de ruas | © colaboradores do OpenStreetMap (licença ODbL) |
| Imagens de satélite | Esri, Maxar, Earthstar Geographics |

A posição das Cavalhadas no mapa é aproximada.

## Créditos e inspiração

Projeto de Bruno Moraes: escolha e tratamento dos dados no QGIS, definição do que o mapa deve mostrar e fazer, direção visual e testes.

O código da interface (HTML, CSS e JavaScript), os ícones em SVG e a limpeza automatizada das estradas foram desenvolvidos **com o auxílio do Claude (IA da Anthropic)**, a partir das minhas orientações e revisões.

O ponto de partida técnico foi o guia *Do QGIS ao WebGIS* (Crossgeo). O visual foi inspirado no mapa turístico impresso "Visite Pirenópolis", sem reproduzir a arte do material original.

## Aviso

Os dados podem ter imprecisões ou estar desatualizados. Confirme horários, acessos e condições de trilhas, cachoeiras e estradas de terra antes de sair.

## Contato

Encontrou um erro ou quer sugerir um lugar? brunomoraes98_@outlook.com
