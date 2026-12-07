<div align="center">
  <img src="assets/saty-logo.png" alt="Saturno dourado com seu sistema de anéis" width="175" />
  <h1>Saty — Saturn Ring Explorer</h1>
  <p><strong>Um laboratório visual para acompanhar as estações e os anéis de Saturno.</strong></p>
  <p>Explore a abertura dos anéis, encontre a Divisão de Cassini e conheça algumas das luas do planeta.</p>
  <p><img src="https://img.shields.io/badge/release-v1.1.0-EDBD79?style=flat-square" alt="Versão 1.1.0" /> <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Vite-6.x-9B5DE5?style=flat-square&logo=vite&logoColor=white" alt="Vite" /></p>
</div>

<p align="center"><img src="assets/saty-preview.png" alt="Prévia do Saty: Saturno em destaque sobre um fundo espacial" width="900" /></p>

<p align="center"><img src="assets/saty-rings.gif" alt="O simulador mostra os anéis de Saturno abrindo e ficando de perfil ao longo do ciclo orbital" width="900" /></p>

## Saturno muda de perspectiva

Saty é um explorador interativo de Saturno e seu sistema de anéis. Avance pelo ano saturniano para observar a abertura aparente mudar: os anéis se abrem, ficam quase de perfil no equinócio e tornam a abrir do lado oposto. Depois, descubra a estrutura dos anéis e conheça Titã, Encélado e Reia.

## Novidades da versão 1.1.0

- Controles de reprodução com velocidades de **0,5×, 1× e 2×**.
- Botão para voltar ao início do ciclo orbital.
- Marcos interativos para saltar entre solstícios e equinócios.
- Guia expansível com a ordem das regiões: **D, C, B, Divisão de Cassini, A, F, G e E**.
- GIF refeito para mostrar a variação dos anéis, o ângulo e o progresso orbital.

## Como explorar

1. Abra **Laboratório de anéis**.
2. Arraste o controle ou selecione um marco de solstício/equinócio.
3. Compare o ângulo aparente e o estado sazonal.
4. Use **Reproduzir**, escolha a velocidade e pause quando quiser.
5. Expanda **Conheça as regiões do sistema de anéis** para ver onde fica a Divisão de Cassini.
6. Na seção **As luas**, selecione Titã, Encélado ou Reia para ler suas características.

## O modelo

Saturno leva cerca de 29,4 anos terrestres para dar uma volta ao redor do Sol e tem o eixo inclinado em aproximadamente 26,73°. Para ilustrar a mudança sazonal, o Saty usa uma curva simplificada:

```text
inclinação assinada = 26,73° × cos(2π × ano / 29,4)
abertura visual = |inclinação assinada|
```

Essa aproximação cria dois momentos de anéis quase de perfil a cada ciclo. O diagrama é **esquemático e sem escala**: não é uma efeméride e não calcula a perspectiva real da Terra em uma data específica.

## Referências

| Característica | Valor aproximado |
| --- | ---: |
| Ano de Saturno | 29,4 anos terrestres |
| Inclinação axial | 26,73° |
| Rotação | 10,7 horas |
| Espessura típica dos anéis principais | 10 metros |
| Divisão de Cassini | Lacuna entre os anéis B e A |

Fontes: [NASA — Saturn Facts](https://science.nasa.gov/saturn/facts/), [NASA — Saturn’s Rings](https://science.nasa.gov/mission/cassini/science/rings/), [NASA — fatos sobre Titã](https://science.nasa.gov/saturn/moons/titan/facts/) e [NASA — missão Cassini](https://science.nasa.gov/mission/cassini/science/overview/).

## Tecnologia

O app usa **TypeScript + Vite**. A tipagem deixa o modelo do ciclo explícito e o Vite gera uma aplicação estática leve. A simulação funciona no próprio navegador e não depende de backend ou chave de API.

## Executar localmente

Requisitos: Node.js 20 ou superior.

```bash
npm install
npm run dev
```

Build e pré-visualização de produção:

```bash
npm run build
npm run preview
```

## Estrutura

```text
Saty/
├── assets/          # Logo, prévia e GIF do ciclo orbital
├── src/
│   ├── main.ts      # Simulação, controles e fichas das luas
│   └── style.css    # Identidade visual responsiva
├── index.html
├── package.json
└── README.md
```

## Acessibilidade e privacidade

Os controles são nativos e rotulados; os marcos orbitais podem ser acessados pelo teclado. A animação decorativa respeita a preferência de movimento reduzido, e a animação do simulador só começa quando acionada. O Saty não coleta nem envia dados pessoais.

---

<div align="center"><sub>Uma órbita completa, muitas coisas para descobrir. Parte da família Sunny ☀️🌙🌍♀️☿♂️♃♄</sub></div>
