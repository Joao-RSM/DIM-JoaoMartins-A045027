## Fase 1 — Mockups e Wireframes (Baixa Fidelidade)

Antes de avançar para a prototipagem de alta definição no Figma, foram elaborados os wireframes de baixa fidelidade para os dois exercícios selecionados (**A** e **B**). Todos os ecrãs foram estruturados desde o início com base na dimensão **Android Compact (360 × 800 px)**, garantindo que a hierarquia visual, o espaçamento e os alvos de toque se adequam a um dispositivo móvel real.

---

### Mockup A — Onboarding App de Fitness (Mobile)

<img width="2000" height="900" alt="imagem" src="https://github.com/user-attachments/assets/1f0b5325-929c-4ca3-84d7-72e741c5ddab" />

**Comentário e Decisões de Design:**
* **Fluxo (5 ecrãs):** O processo foi dividido em etapas curtas e sequenciais (*Boas-vindas*, *Autenticação*, *Criação de perfil*, *Objetivos de treino* e *Plano de treino*) com uma barra de progresso no topo (`Passo 1 de 4` a `Passo 4 de 4`) para dar visibilidade constante ao utilizador.
* **Autenticação (Ecrã 02):** Destaque para os botões de acesso rápido (Google, Meta e Apple) acima do registo tradicional por e-mail e password.
* **Organização (Ecrã 03):** Na criação de perfil, os dados biométricos (**Peso** e **Altura**) foram colocados lado a lado para otimizar o espaço vertical, permitindo integrar no mesmo ecrã a escolha de avatar/foto de perfil com um seletor centralizado.
* **Definição de metas (Ecrãs 04 e 05):** Cartões de seleção única com estado ativo bem diferenciado, acompanhados de um seletor simples para a frequência semanal e um ecrã final de resumo do plano gerado.

---

### Mockup B — Lista de Tarefas (Mobile)

<img width="2001" height="829" alt="imagem" src="https://github.com/user-attachments/assets/f1bb951a-5577-4a84-8bd8-f77578cfc938" />

**Comentário e Decisões de Design:**
* **Visionamento e hierarquia (Ecrã 01):** Separação visual clara entre tarefas *Pendentes* e *Concluídas*, complementada por filtros rápidos no topo.
* **Criação em contexto (Ecrã 02):** Utilização de um painel modal inferior (*bottom sheet*) para criar uma nova tarefa (título, descrição e data limite), mantendo a lista visível em segundo plano para preservar o contexto de navegação.
* **Consulta e edição (Ecrãs 03 e 04):** Ecrã dedicado para leitura completa dos detalhes da tarefa, com ações diretas para marcar como concluída ou editar os campos.
* **Prevenção de erros (Ecrã 05):** A ação destrutiva de eliminar uma tarefa foi protegida por uma caixa de diálogo de confirmação (*«Eliminar tarefa?»*) antes da remoção definitiva, respeitando as heurísticas de usabilidade.

---
