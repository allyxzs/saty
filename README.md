<div align="center">
  <img src="assets/saty-logo.png" alt="Saturno dourado com seu sistema de anéis" width="190" />
  <h1>Saty — Saturn Ring Explorer</h1>
  <p><strong>Explore a dança dos anéis e as estações do gigante dourado.</strong></p>
  <p>Uma experiência interativa para observar a abertura aparente dos anéis de Saturno e conhecer algumas de suas luas.</p>
  <p><img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Vite-6.x-9B5DE5?style=flat-square&logo=vite&logoColor=white" alt="Vite" /> <img src="https://img.shields.io/badge/release-v1.0.0-EDBD79?style=flat-square" alt="Versão 1.0.0" /></p>
</div>

<p align="center"><img src="assets/saty-preview.png" alt="Prévia da interface do Saty" width="920" /></p>

> Mais um destino na família Sunny: um laboratório visual para descobrir Saturno e seus anéis.

## Conheça o Saty

Saty é um explorador planetário interativo. Use o simulador para acompanhar uma representação simplificada da inclinação aparente dos anéis ao longo de um ano saturniano. Veja os anéis ficarem quase de perfil e voltarem a se abrir. Depois, explore informações sobre Titã, Encélado e Reia.

## O que você pode explorar

- **Ciclo orbital:** avance o controle pelo ano de Saturno ou reproduza e pause a animação.
- **Abertura dos anéis:** veja a inclinação aparente variar entre 0° e 26,73°.
- **Divisão de Cassini:** localize a lacuna que separa os anéis A e B.
- **Luas de Saturno:** selecione Titã, Encélado ou Reia para ver informações sobre cada mundo.
- **Design responsivo:** interface adaptada para telas grandes e pequenas, sem backend ou serviços externos em tempo de execução.

<p align="center"><img src="assets/saty-rings.gif" alt="Animação da abertura e do fechamento aparente dos anéis de Saturno" width="860" /></p>

## Como funciona a simulação

Saturno leva aproximadamente 29,4 anos terrestres para completar uma órbita ao redor do Sol. Com o eixo inclinado em cerca de 26,73°, a orientação dos anéis muda em relação ao Sol e à Terra. Os anéis ficam quase de perfil duas vezes por órbita.

Para demonstrar essa variação, o Saty usa uma curva cossenoidal simplificada ao longo do ciclo:

```text
inclinação assinada = 26,73° × cos(2π × ano / 29,4)
abertura visual = |inclinação assinada|
```

A visualização é esquemática, sem escala e não representa uma efeméride ou uma previsão observacional exata. Ela ilustra como o ângulo dos anéis muda no decorrer das estações de Saturno.

## Fatos de referência

| Característica | Valor aproximado |
| --- | ---: |
| Duração do ano saturniano | 29,4 anos terrestres |
| Inclinação do eixo | 26,73° |
| Duração de cada estação | Mais de 7 anos terrestres |
| Rotação de Saturno | Cerca de 10,7 horas |
| Espessura típica dos anéis principais | Cerca de 10 metros |
| Divisão de Cassini | Lacuna entre os anéis B e A |

As referências principais são [NASA — Saturn Facts](https://science.nasa.gov/saturn/facts/) e [NASA — Saturn’s Rings](https://science.nasa.gov/mission/cassini/science/rings/). As características das luas foram resumidas a partir das páginas da NASA sobre [Titã](https://science.nasa.gov/saturn/moons/titan/facts/) e da missão Cassini em [Encélado](https://science.nasa.gov/mission/cassini/science/overview/).

## Tecnologia

**TypeScript + Vite** é uma escolha adequada para o Saty: deixa os cálculos da simulação explícitos e tipados, mantém a experiência rápida e produz um app estático leve. A interação funciona no próprio navegador.

## Executar localmente

Requisitos: Node.js 20 ou superior.

```bash
npm install
npm run dev
```

Para gerar e visualizar a versão de produção:

```bash
npm run build
npm run preview
```

## Estrutura do projeto

```text
Saty/
├── assets/          # Logo, prévia e GIF da simulação
├── src/
│   ├── main.ts      # Modelo do ciclo e painel das luas
│   └── style.css    # Identidade visual responsiva
├── index.html
├── package.json
└── README.md
```

## Acessibilidade e privacidade

O controle do ciclo usa um slider nativo rotulado, os botões de animação comunicam seu estado e as animações decorativas respeitam a preferência por movimento reduzido. O app não coleta nem envia dados pessoais.

---

<div align="center"><sub>Uma órbita completa, muitas coisas para descobrir. Parte da família Sunny ☀️🌙🌍♀️☿♂️♃♄</sub></div>
