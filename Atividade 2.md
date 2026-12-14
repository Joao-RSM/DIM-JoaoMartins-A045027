> **Protótipos Finais (Figma):** [Abrir protótipos — DIM · Atividade 2](https://www.figma.com/design/mNqooLfkf2jBmSYCkXIxmf/DIM---Atividade--2?node-id=0-1&t=jlbNBMsELpAvuk4d-1)

## Fase 1 — Mockups e Wireframes (Baixa Fidelidade)

Todos os ecrãs foram estruturados desde o início com base na dimensão **Android Compact (360 × 800 px)**, garantindo que a hierarquia visual, o espaçamento e os alvos de toque se adequam a um dispositivo móvel real.

---

### Mockup A — Onboarding App de Fitness (Mobile)

<img width="2000" height="830" alt="imagem" src="https://github.com/user-attachments/assets/03e5642b-555c-48aa-8a89-17dfdd5fe139" />

**Comentários:**
- **Fluxo (5 ecrãs):** O processo foi dividido em etapas curtas e sequenciais (*Boas-vindas*, *Autenticação*, *Criação de perfil*, *Objetivos de treino* e *Plano de treino*) com uma barra de progresso no topo (`Passo 1 de 4` a `Passo 4 de 4`) para dar visibilidade constante ao utilizador.
- **Autenticação (Ecrã 02):** Destaque para os botões de acesso rápido (Google, Meta e Apple) acima do registo tradicional por e-mail e password.
- **Organização (Ecrã 03):** Na criação de perfil, os dados biométricos (**Peso** e **Altura**) foram colocados lado a lado para otimizar o espaço vertical, permitindo integrar no mesmo ecrã a escolha de avatar/foto de perfil com um seletor centralizado.
- **Definição de metas (Ecrãs 04 e 05):** Cartões de seleção única com estado ativo bem diferenciado, acompanhados de um seletor simples para a frequência semanal e um ecrã final de resumo do plano gerado.

---

### Mockup B — Lista de Tarefas (Mobile)

<img width="2001" height="829" alt="imagem" src="https://github.com/user-attachments/assets/f1bb951a-5577-4a84-8bd8-f77578cfc938" />

**Comentários:**
- **Visionamento e hierarquia (Ecrã 01):** Separação visual clara entre tarefas *Pendentes* e *Concluídas*, complementada por filtros rápidos no topo.
- **Criação em contexto (Ecrã 02):** Utilização de um painel modal inferior (*bottom sheet*) para criar uma nova tarefa (título, descrição e data limite), mantendo a lista visível em segundo plano para preservar o contexto de navegação.
- **Consulta e edição (Ecrãs 03 e 04):** Ecrã dedicado para leitura completa dos detalhes da tarefa, com ações diretas para marcar como concluída ou editar os campos.
- **Prevenção de erros (Ecrã 05):** A ação destrutiva de eliminar uma tarefa foi protegida por uma caixa de diálogo de confirmação (*«Eliminar tarefa?»*) antes da remoção definitiva, respeitando as heurísticas de usabilidade.

---

## Fase 2 — Protótipos

### App A — Onboarding App de Fitness

**Progresso 1**
<img width="1058" height="699" alt="image" src="https://github.com/user-attachments/assets/7883aa13-435d-4263-b2b4-d94463e7e7af" />

**Progresso 2**
<img width="1617" height="642" alt="image" src="https://github.com/user-attachments/assets/d131239d-24c5-4a08-b448-56c193bd41c1" />

**Protótipo Final (Mobile)**
<img width="2135" height="1002" alt="App Fitness (2)" src="https://github.com/user-attachments/assets/bbcc8f21-c41b-4098-8a95-66cd9228a56e" />

**Comentários sobre a evolução e solução final (App A):**
- **Do esqueleto à estrutura completa (Progresso 1 → Progresso 2):** Na primeira iteração definiram-se os três primeiros ecrãs base e a disposição dos campos (*Peso* e *Altura* lado a lado e o contentor de foto de perfil com ícone `+`). No *Progresso 2*, o fluxo foi expandido para os 5 ecrãs completos, integrando a ilustração principal no ecrã de boas-vindas e a estrutura dos cartões de objetivos e resumo do plano.
- **Refinamento visual e affordances (Protótipo Final):** Adição dos logótipos oficiais nos botões de autenticação federada (Google, Meta e Apple) com o separador `"ou com e-mail"`, inclusão de texto de ajuda (*placeholders*) e indicadores de lista suspensa (*dropdowns*) na faixa etária e na frequência semanal (`"Seleciona os dias"`).
- **Feedback visual e hierarquia:** Aplicação de ícones vetoriais e botões de seleção (*radio buttons*) com destaque verde (`#16A34A`) na opção selecionada (*Mais energia*), além de um cartão de destaque verde suave no resumo do *Plano de Arranque* e ligações interativas entre todos os passos.

---

### App B — Lista de Tarefas (Mobile)

**Progresso 1**
<img width="1485" height="648" alt="image" src="https://github.com/user-attachments/assets/d9c0142e-e7b0-4ff2-8a6a-27e539ae615b" />

**Progresso 2**
<img width="1615" height="647" alt="image" src="https://github.com/user-attachments/assets/e8be3a78-4ea9-48fc-b402-0d653ad1c67f" />

**Protótipo Final (Mobile)**
<img width="2135" height="1002" alt="Lista Tarefas" src="https://github.com/user-attachments/assets/180a7edb-6183-455a-93a4-ee6ac6f53754" />

**Comentários sobre a evolução e solução final (App B):**
- **Contextualização dos modais e estados (Progresso 1 → Progresso 2):** Inicialmente, os ecrãs de *Nova tarefa* e *Eliminar tarefa?* surgiam isolados sobre fundo branco e as tarefas não tinham caixas de seleção. Na segunda etapa, adicionou-se o contador superior (`3 pendentes`), as caixas de seleção (*checkboxes*) nas tarefas pendentes, o contexto da lista por trás do painel inferior e a diferenciação a vermelho na ação de eliminar.
- **Contraste, foco e semântica cromática (Protótipo Final):** Introdução de uma camada escura semitransparente (*overlay*) por trás do *bottom sheet* de criação e do diálogo de confirmação para focar a atenção do utilizador na tarefa em curso.
- **Acabamento de interface:** Destaque azul no filtro ativo (`✓ Todas`), etiquetas de data com ícone de calendário, estado concluído com visto verde e texto rasurado, e botões de ação com hierarquia clara (azul primário para confirmar/guardar, contorno azul para editar e vermelho com ícone de reciclagem para ações destrutivas).

---

### Recursos Externos e Licenças
- **Ilustração do ecrã inicial (App A — Ecrã 01):** Imagem gerada através da funcionalidade de IA de geração de imagens do Figma.
