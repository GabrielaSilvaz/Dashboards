# Dashboard de contratos

Painel para acompanhar contratos por status, consultor e estado, com calendário de reajustes e auditoria da qualidade do cadastro.

> ⚠️ Todos os nomes, empresas e números são **fictícios**, apenas para demonstração.

## Páginas

- **Visão geral**: total de contratos, KPIs por status (ativo, vencido, distrato, sem data, outros), barras por consultor, gráfico de rosca e colunas de proporção
- **Contratos por estado**: mapa do Brasil colorido por faixa de contratos; clique num estado para ver as empresas
- **Próximos reajustes**: tabela filtrada por prazo ou mês, mais um calendário mensal com os dias de pico
- **Auditoria interna**: medidor de conformidade (contratos com vigência cadastrada × meta), fichas por consultor e pendências de cadastro

## Recursos

- Filtro por consultor (menu ou clique nas barras, colunas e fichas)
- Tema claro e escuro
- Animação de abertura e números que contam até o valor final
- Layout responsivo e menu lateral recolhível
- Respeita `prefers-reduced-motion`

## Tecnologias

HTML, CSS e JavaScript com [Vue 3](https://vuejs.org/) (incluído em `vendor/`, sem build e sem internet além das fontes do Google).

## Como rodar

Abra o `index.html` no navegador.

Para publicar no **GitHub Pages**: *Settings → Pages → Branch: main / root*.

## Estrutura

```
├── index.html            # estilos e template da tela
├── app.js                # dados fictícios e lógica (gráficos, filtros, mapa, auditoria)
├── logo.svg              # logo genérica
└── vendor/
    ├── vue.global.prod.js
    └── LICENSE           # licença MIT do Vue
```

## Usando dados reais

No começo do `app.js`, troque as listas `consultants`, `reajustes`, `counts` (contratos por UF) e `empresas`.
