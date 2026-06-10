<div align="center">

<img src="https://avatars.githubusercontent.com/u/282925572?s=200&v=4" alt="Aquvaris AI" width="80" style="border-radius: 12px"/>

# Aquvaris AI — Design System

**Sistema de design e arquitetura de interface para a plataforma Aquvaris**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](#)
[![React](https://img.shields.io/badge/React-Next.js-61DAFB?style=flat&logo=react&logoColor=black)](#)
[![Tailwind](https://img.shields.io/badge/CSS-Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow?style=flat)](#)

[← Voltar para a plataforma](https://github.com/aquvarisAI/aquvaris-platform) · [AI Models](https://github.com/aquvarisAI/aquvaris-ai-models) · [Inspection Engine](https://github.com/aquvarisAI/aquvaris-inspection-engine)

</div>

---

## Sobre este repositório

Este repositório define a **identidade visual, componentes de interface e padrões de design** da plataforma Aquvaris. Garante consistência visual entre todos os módulos — do mapa inteligente aos formulários de inspeção.

---

## Responsabilidades

| Módulo | Descrição |
|--------|-----------|
| **Tokens de design** | Cores, tipografia, espaçamento e bordas padronizados |
| **Componentes base** | Botões, inputs, cards, badges, tabelas e modais |
| **Componentes de dados** | Gráficos, indicadores, gauges e mapas de calor |
| **Layout e navegação** | Sidebar, header, breadcrumbs e estrutura de páginas |
| **Tema ambiental** | Paleta de cores e ícones específicos para dados ambientais |

---

## Paleta de cores

| Nome | Hex | Uso |
|------|-----|-----|
| `aquvaris-green` | `#1D9E75` | Primária — status normal, aprovado |
| `aquvaris-blue` | `#185FA5` | Informação — dados, métricas |
| `aquvaris-amber` | `#BA7517` | Atenção — alertas moderados |
| `aquvaris-red` | `#A32D2D` | Crítico — anomalias, risco alto |
| `aquvaris-dark` | `#1E2327` | Fundo principal |
| `aquvaris-surface` | `#2C3137` | Cards e painéis |

---

## Componentes planejados

```
components/
├── base/
│   ├── Button/           ← ações primárias e secundárias
│   ├── Badge/            ← status (normal · atenção · crítico)
│   ├── Card/             ← containers de dados
│   └── Input/            ← formulários de inspeção
├── data/
│   ├── MetricCard/       ← indicadores com valor e tendência
│   ├── AlertBanner/      ← alertas ambientais
│   ├── ScoreGauge/       ← pontuação de conformidade
│   └── TrendChart/       ← gráficos de série temporal
├── layout/
│   ├── Sidebar/          ← navegação principal
│   ├── Header/           ← barra superior
│   └── PageWrapper/      ← estrutura de páginas
└── map/
    ├── MapLayer/         ← camadas de análise territorial
    └── MarkerCluster/    ← agrupamento de ativos no mapa
```

---

## Princípios de design

**Clareza operacional** — interfaces para tomada de decisão devem ser rápidas de ler. Dados críticos em destaque, sem ruído visual.

**Hierarquia de risco** — vermelho para crítico, âmbar para atenção, verde para normal. Consistente em todos os módulos.

**Densidade informacional** — dashboards ambientais precisam mostrar muitos dados. Componentes compactos e escaneáveis.

**Responsivo para campo** — formulários de inspeção são usados em tablets e celulares. Mobile-first nos componentes do Inspection Engine.

---

## Stack técnica

| Camada | Tecnologia |
|--------|-----------|
| Framework | React + Next.js + TypeScript |
| Estilização | Tailwind CSS |
| Ícones | Lucide React |
| Documentação | Storybook (planejado) |

---

## Roadmap

- [x] Estrutura do repositório
- [ ] Tokens de design (cores, tipografia, espaçamento)
- [ ] Componentes base (Button, Badge, Card, Input)
- [ ] Componentes de dados (MetricCard, AlertBanner, ScoreGauge)
- [ ] Componentes de mapa (MapLayer, MarkerCluster)
- [ ] Documentação com Storybook
- [ ] Integração com aquvaris-platform

---

## Fundadora

**Bruna Preschadt de Oliveira** — Data Engineer & AI Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bruna%20Preschadt-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/bruna-preschadt-de-oliveira-1550ab1ab/)
[![GitHub](https://img.shields.io/badge/GitHub-bpreschac--gif-181717?style=flat&logo=github)](https://github.com/bpreschac-gif)
[![Kaggle](https://img.shields.io/badge/Kaggle-brunapreschadt-20BEFF?style=flat&logo=kaggle)](https://www.kaggle.com/brunapreschadt)

---

<div align="center">
<sub>Aquvaris AI © 2025 · Inteligência ambiental e operacional · Brasil</sub>
</div>
