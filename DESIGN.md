# Road Agêntica — sistema de design

## Modo e tese

- **Modo da superfície:** leitura e onboarding.
- **Tese:** manual editorial com índice de jornada. A pessoa entende o projeto e escolhe uma ação concreta sem atravessar um relatório longo.
- **Evitar:** landing page genérica de IA, excesso de cards iguais, gradientes roxos, ilustrações futuristas, métricas inventadas e jargão sem explicação.

## Atmosfera

Sóbria, editorial, clara e confiável. O site deve parecer um manual vivo de uma organização que está aprendendo a trabalhar com agentes, não uma campanha de tecnologia.

## Cores

### Tema claro

| Papel | Valor | Uso |
|---|---|---|
| Paper | `#f2f5f3` | fundo principal |
| Paper strong | `#e8eeeb` | áreas de contraste discreto |
| Surface | `#ffffff` | superfícies de leitura |
| Ink | `#142328` | texto principal |
| Ink soft | `#3d4f54` | texto de apoio |
| Muted | `#617277` | metadados, com contraste AA |
| Accent | `#0d665b` | ação, orientação e estado ativo |
| Accent strong | `#084f47` | hover e ênfase |
| Accent faint | `#eaf4f1` | seleção e fundo contextual |
| Line | `#d7e0dc` | divisórias |

O tema escuro é derivado das mesmas funções no `index.html`.

## Tipografia

- **Títulos:** Georgia, Iowan Old Style ou Times New Roman.
- **Corpo:** stack nativa do sistema.
- **Dados e pequenos rótulos:** stack monospace apenas quando representa índice, categoria ou medida.
- Corpo principal com 16 px ou mais; descrições compactas de navegação e legendas podem usar 14–15 px com contraste AA.
- Textos longos limitados a aproximadamente 65–75 caracteres por linha.
- Títulos com `text-wrap: balance`.

## Estrutura

1. Navegação fixa.
2. Primeira viewport com tese e quatro jornadas.
3. Definição curta da Road Agêntica.
4. Universo e diagrama do sistema.
5. Metodologia em sequência.
6. Guia prático por situação.
7. Escopo e autonomia.
8. Dicionário pesquisável.
9. Evolução e encerramento.

## Componentes

- **Journey board:** quatro entradas por intenção.
- **System map:** relação entre pessoas, fontes, Roadzinho, Segundo Cérebro e responsabilidade humana.
- **Method track:** sequência numerada; números só existem porque a ordem importa.
- **Scenario:** disclosure nativo com situação, exemplo copiável e validação.
- **Scope band:** estados dentro do escopo, confirmar e protegido.
- **Glossary:** definition list pesquisável; mostra oito termos prioritários até a pessoa expandir ou buscar.
- **Evolution list:** fases de maturidade, sem métricas inventadas.

## Interação

- Alvos de toque com pelo menos 44 px.
- `focus-visible` em todos os elementos interativos.
- Hover e active discretos.
- Conteúdo permanece visível sem JavaScript; busca e cópia são melhorias progressivas.
- Respeitar `prefers-reduced-motion`.

## Responsividade

- Desktop: composição em duas colunas quando houver relação entre narrativa e ferramenta.
- Tablet: reduzir para uma coluna e manter índice próximo do conteúdo.
- Mobile: navegação compacta, jornada antes da explicação longa, CTAs em largura total, diagrama vertical, método em uma coluna e glossário colapsado inicialmente.
- Nunca criar rolagem horizontal de conteúdo.

## Limites de conteúdo público

Não publicar:

- credenciais, tokens ou identificadores sensíveis;
- rotas e identidades executoras;
- autorizações nominais;
- procedimentos detalhados de reparo;
- dados internos de clientes, pessoas ou finanças;
- capacidades não verificadas.

O site explica o modelo. As políticas internas vigentes autorizam ou bloqueiam operações reais.

## QA obrigatório

- Capturas desktop e mobile.
- Sem overflow horizontal.
- Contraste mínimo WCAG AA.
- Navegação por teclado.
- Busca do glossário.
- Abertura dos cenários.
- Cópia ou seleção do exemplo.
- Scan de conteúdo sensível.
- Readback do GitHub Pages após publicação.
