# Road Agêntica — sistema de design

## Modo e tese

- **Modo da superfície:** leitura e onboarding.
- **Tese:** manual Road com índice de jornada. A pessoa entende o projeto e escolhe uma ação concreta sem atravessar um relatório longo.
- **Fonte visual oficial:** pasta `ID_Road`, `ROAD_GUIDE-DE-USO.pdf` (2024) e tokens canônicos da identidade interna.
- **Evitar:** landing page genérica de IA, excesso de cards iguais, gradiente em todas as áreas, ilustrações futuristas, métricas inventadas e jargão sem explicação.

## Atmosfera

Tecnológica, direta, clara e confiável. O site usa o dark Road como base, com magenta e roxo para hierarquia, sem virar campanha genérica de tecnologia.

## Cores

### Paleta oficial Road

| Token | Valor | Uso |
|---|---|---|
| Near black | `#1A1A1A` | base, superfícies e navegação |
| Black | `#000000` | áreas de máximo contraste |
| Magenta Road | `#E54988` | ação, orientação e destaque principal |
| Purple neon | `#B250FF` | estado ativo, links e destaque secundário |
| Deep purple | `#561281` | profundidade e áreas institucionais |
| White | `#FFFFFF` | texto principal sobre fundo escuro |
| Muted | `#B8AEBD` | texto de apoio com contraste AA |

Gradientes são pontuais e sempre preservam predominância do preto.

## Tipografia

- **Títulos e labels:** Inter Semibold em caixa alta ou com peso alto como fallback autorizado para Stratos/Futuru.
- **Corpo:** Inter oficial hospedada localmente.
- **Dados e pequenos rótulos:** Inter com caixa alta, tracking curto e linguagem gráfica `[]`, `<>`, `//`.
- Futuru não é publicado como webfont enquanto a licença de distribuição web não estiver confirmada.
- Corpo principal com 16 px ou mais; descrições compactas de navegação e legendas podem usar 14–15 px com contraste AA.
- Textos longos limitados a aproximadamente 65–75 caracteres por linha.
- Títulos com `text-wrap: balance`.

## Estrutura

1. Navegação fixa.
2. Primeira viewport com tese e quatro jornadas.
3. Definição curta da Road Agêntica.
4. Universo e diagrama do sistema.
5. Metodologia em sequência.
6. Guia prático por situação, com mensagens literais e ações seguras.
7. Nota curta de escopo e modelos copiáveis.
8. Dicionário pesquisável.
9. Evolução e encerramento.

## Componentes

- **Journey board:** quatro entradas por intenção.
- **System map:** relação entre pessoas, fontes, Roadzinho, Segundo Cérebro e responsabilidade humana.
- **Method track:** sequência numerada; números só existem porque a ordem importa.
- **Scenario:** disclosure nativo com situação, exemplo copiável, validação e, em falhas, mensagem literal da superfície.
- **Error card:** mensagem literal do Discord acompanhada somente da ação segura que a pessoa pode executar.
- **Scope note:** lembrete curto de que autonomia depende de pessoa, canal, perfil, ferramenta, recurso, ação, volume e destino; não usar semáforo duplicado.
- **Model kit:** modelos copiáveis de pedido geral, automação, diagnóstico, escopo e falha de rotina.
- **Glossary:** definition list pesquisável; mostra oito termos prioritários até a pessoa expandir ou buscar.
- **Evolution list:** fases de maturidade, sem métricas inventadas.

## Logo

- Usar somente `assets/road-logo-white.png` e `assets/road-logo-color.png`, derivados da pasta oficial `ID_Road/Logos`.
- Em fundo escuro, usar o logo branco.
- Não recriar a marca em texto, monograma ou ícone improvisado.
- Não usar ativos de `Old` nem de `.ag [NÃO USAR]`.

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
