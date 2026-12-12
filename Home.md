# Moi

Moi é uma linguagem de programação cuja implementação avança junto com seu próprio compilador, escrito em Moi. O objetivo central do projeto é desenvolver um compilador que consiga compilar seu próprio código, ampliando a linguagem em etapas verificáveis.

## Focos e objetivos

- **Autocompilação:** desenvolver o compilador na própria linguagem e avançar gradualmente até compilar seus próprios fontes.
- **Crescimento incremental:** cada etapa deve usar recursos que o compilador anterior já entende.
- **Semântica e diagnósticos definidos:** especificar o que é aceito, o que é rejeitado e como erros são apresentados.
- **Backends e runtime em Moi:** manter a implementação do compilador e do runtime em Moi; código C/C++ não será uma implementação paralela.
- **Evidência reproduzível:** medir cada avanço com builds, fixtures, comparações e hashes. Autocompilação, ponto fixo e independência da cadeia de confiança são marcos distintos.
- **Limites explícitos:** documentar o subconjunto implementado e as diferenças em relação ao compilador de referência `moisc`.

## Estado atual

O repositório contém um compilador em Moi, um executor SnBC escrito em Moi e um backend nativo qualificado para `aarch64-apple-darwin`. Há evidência de compilação e execução de programas no subconjunto atual e de builds consecutivos que produzem a mesma imagem SnBC.

Isso ainda não significa compatibilidade completa com `moisc`, suporte nativo a todas as plataformas, nem uma cadeia independente de bootstrap. O backend nativo ainda depende das ferramentas de montagem e linkedição do host.

## Roadmap

1. **Consolidar os contratos e o subconjunto:** especificar recursos aceitos, rejeitados, diagnósticos e critérios de comparação.
2. **Completar a arquitetura do compilador:** avançar para unidades de origem por arquivo, contratos tipados entre fases e análise semântica completa.
3. **Ampliar o IR tipado:** fazer os backends consumirem uma representação intermediária validada para todas as construções aceitas.
4. **Expandir os backends:** manter Darwin como alvo qualificado e, depois, implementar e qualificar outros alvos, incluindo Linux/x86-64.
5. **Aumentar compatibilidade:** ampliar a matriz de diferenças, os projetos, a CLI e os diagnósticos, sem declarar compatibilidade que ainda não foi medida.
6. **Fortalecer o bootstrap e a distribuição:** melhorar builds limpos, reprodutibilidade, proveniência e automação de release.
7. **Investigar raiz independente e DDC:** definir e demonstrar uma cadeia de confiança independente; esse marco permanece não comprovado.

O roadmap é orientado por evidências e dependências, não por datas fixas. Uma etapa avança quando seus critérios de validação são atendidos.

## Páginas da Wiki

- [Objetivos e princípios](Objetivos-e-principios)
- [Roadmap e estado](Roadmap-e-estado)

## Documentação técnica

- [README do repositório](https://github.com/moislang/moil/blob/master/README.md)
- [Visão geral da arquitetura](https://github.com/moislang/moil/blob/master/docs/architecture/overview.md)
- [Etapas do roadmap](https://github.com/moislang/moil/blob/master/docs/roadmap/stages.md)
- [Subconjunto atual e limitações](https://github.com/moislang/moil/blob/master/docs/roadmap/subset.md)
- [Avaliação de maturidade](https://github.com/moislang/moil/blob/master/docs/roadmap/maturity.md)
- [Mapa de implementação](https://github.com/moislang/moil/blob/master/docs/roadmap/implementation-map.md)