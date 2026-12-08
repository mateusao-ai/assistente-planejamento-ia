# 🚀 Assistente de Planejamento com IA + Notion

Um sistema prático que une um **Planner estruturado no Notion** e um **conjunto de habilidades reutilizáveis de IA** para transformar qualquer objetivo (estudo, carreira ou negócio) em um plano executável, adaptado à rotina real e fácil de acompanhar.

---

## 🎯 O Problema e o Diferencial

**O problema:** A maioria das pessoas até define metas, mas trava na hora de quebrá-las em tarefas concretas, encaixá-las na rotina semanal ou retomar o ritmo quando surge um imprevisto. Além disso, usar IA do zero toda vez exige repetir prompts longos e explicar o contexto novamente.

**O diferencial:** Este assistente combina **estrutura visual e cálculo automático no Notion** com **habilidades padronizadas de IA**. Em vez de criar um plano estático que fica esquecido, as habilidades funcionam como um método repetível: você escolhe qualquer objetivo novo e a IA já sabe exatamente como esclarecê-lo, planejá-lo, adaptá-lo à sua semana, antecipar obstáculos e revisar o progresso.

---

## 🛠️ Ferramentas e Recursos Utilizados

* **Notion:** Escolhido como central de organização por permitir relacionar bases de dados e automatizar o acompanhamento visual.
  * *Bases de dados relacionais (Relation):* Conectam objetivos, tarefas, rotina e obstáculos sem duplicar informações.
  * *Rollup:* Calcula automaticamente a porcentagem de conclusão de cada objetivo com base nas tarefas marcadas como concluídas.
  * *Notion AI (opcional):* Permite acionar as habilidades diretamente dentro da página do objetivo.
* **ChatGPT (Projetos / Instruções Personalizadas):** Escolhido para armazenar e executar as habilidades reutilizáveis com maior limite de uso e facilidade de refinamento dos prompts.

---

## 🗂️ Estrutura do Planner no Notion

O Planner foi construído com **4 bases de dados interligadas** para cobrir todo o ciclo do planejamento:

| Base de Dados | Propriedades Principais | Relações e Automações |
| :--- | :--- | :--- |
| **1. Objetivos** | Nome, Frase Clara, Critério de Conclusão, Sinais de Progresso, Data de Revisão, Status | **Rollup** que calcula a `% de Progresso` puxando as tarefas concluídas do *Plano de Ação*. |
| **2. Plano de Ação** | Tarefa, Semana/Prazo, Prioridade, Estimativa de Tempo, Status (`Não iniciado`, `Em andamento`, `Concluído`) | **Relation** vinculada à base *Objetivos*. |
| **3. Rotina Semanal** | Dia da Semana, Bloco de Horário, Nível de Energia (`Alta`, `Média`, `Baixa`), Tarefa Alocada | **Relation** vinculada à base *Plano de Ação*. |
| **4. Obstáculos e Planos B** | Obstáculo Previsto, Gatilho, Alternativa (Plano B), Status | **Relation** vinculada à base *Objetivos*. |

> ![Visão geral do Planner](./Image1.jpeg)

---

## 🧠 Habilidades Criadas (Instruções Reutilizáveis)

Todas as habilidades foram escritas de forma genérica para funcionarem com qualquer objetivo e seguindo a boa prática de **compartilhar apenas o contexto necessário, sem dados pessoais ou confidenciais**.

### 1. Esclarecer e Registrar Objetivo
* **Descrição:** Transforma uma ideia vaga em um objetivo concreto, mensurável e com data de revisão definida.
* **Instrução aplicada:**
> Atue como um especialista em planejamento. Sempre que eu apresentar um objetivo inicial ou vago, faça até 3 perguntas rápidas para entender meu prazo, disponibilidade e nível atual (sem pedir dados pessoais ou confidenciais). Em seguida, estruture e entregue:
> 1. Uma frase clara do objetivo;
> 2. O critério objetivo de conclusão;
> 3. Sinais observáveis de progresso;
> 4. Uma data recomendada de revisão.

### 2. Transformar Objetivo em Plano de Ação
* **Descrição:** Quebra o objetivo estruturado em marcos e tarefas pequenas, prontas para cadastrar no Notion.
* **Instrução aplicada:**
> Com base no objetivo já esclarecido, crie um plano de ação dividido por semanas ou etapas. Cada tarefa deve ser específica, começar com um verbo de ação e ter uma estimativa realista de tempo. Formate a saída em tabela (Tarefa | Prazo/Semana | Estimativa de Tempo | Prioridade) para facilitar a importação no Notion.

### 3. Adaptar o Plano à Rotina
* **Descrição:** Distribui as tarefas nos horários livres reais da semana, respeitando o nível de energia e evitando sobrecarga.
* **Instrução aplicada:**
> Receba a lista de tarefas da semana e os meus horários livres disponíveis. Aloque cada tarefa em blocos de tempo realistas, colocando atividades mais complexas nos horários de maior energia e deixando uma margem de segurança de 20% para imprevistos. Se o volume de tarefas não couber na semana, sugira o que priorizar e o que mover para a semana seguinte.

### 4. Antecipar Obstáculos e Definir Alternativas (Plano B)
* **Descrição:** Mapeia os riscos mais prováveis de travamento ou desistência e cria respostas rápidas para cada um.
* **Instrução aplicada:**
> Analise o objetivo e a rotina semanal informados e liste os 3 obstáculos mais prováveis que podem atrapalhar a execução (ex: cansaço, falta de tempo, dificuldade técnica). Para cada obstáculo, defina: o gatilho (como perceber que está acontecendo) e um Plano B prático e enxuto para manter a constância sem abandonar o plano.

### 5. Revisar o Progresso
* **Descrição:** Compara o planejado com o realizado, aponta inconsistências nos registros e ajusta a semana seguinte.
* **Instrução aplicada:**
> Analise o resumo das tarefas concluídas, pendentes e eventuais evidências de progresso (como notas ou entregas) que eu enviar. Identifique:
> 1. O que funcionou bem;
> 2. Possíveis divergências entre os registros e o status das tarefas;
> 3. Até 3 ajustes práticos para a próxima semana.

---

## 💻 Demonstração Prática (Estudo de Caso Fictício)

Para testar e validar o assistente sem expor dados pessoais, foi utilizado um objetivo fictício de carreira em tecnologia.

### Etapa 1: Objetivo Esclarecido (Habilidade 1)
* **Frase clara:** Ser aprovado na certificação *AWS Certified Cloud Practitioner* em 8 semanas, estudando 5 horas por semana.
* **Critério de conclusão:** Atingir pelo menos 80% de acerto em 3 simulados oficiais consecutivos e realizar a prova.
* **Sinais observáveis de progresso:** Módulos teóricos concluídos no Planner, evolução das notas nos simulados e flashcards revisados.
* **Data de revisão:** Todos os domingos às 19h (revisão semanal) e ao final da Semana 4 (revisão intermediária).

### Etapa 2: Amostra do Plano de Ação (Habilidade 2)
| Tarefa | Prazo | Estimativa | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- |
| Estudar Módulo 1: Conceitos de Nuvem | Semana 1 | 3h | Alta | Concluído |
| Criar flashcards dos serviços principais (EC2, S3, RDS) | Semana 2 | 2h | Média | Concluído |
| Realizar Simulado Diagnóstico #1 | Semana 3 | 1h30 | Alta | Em andamento |
| Revisar erros do Simulado #1 e focar em Segurança/IAM | Semana 4 | 2h30 | Alta | Não iniciado |

### Etapa 3: Rotina Semanal Adaptada (Habilidade 3)
* **Terça-feira (20h às 21h30):** Estudo teórico + resumo (1h30 — Energia Média).
* **Quinta-feira (20h às 21h30):** Estudo teórico + flashcards (1h30 — Energia Média).
* **Sábado (09h às 11h):** Simulado prático + revisão de erros (2h — Energia Alta).

### Etapa 4: Obstáculos e Planos B (Habilidade 4)
* **Obstáculo:** Chegar esgotado do trabalho na quinta-feira e pular o estudo.
  * **Gatilho:** Pensar em "deixar para depois" às 19h30.
  * **Plano B:** Fazer apenas 20 minutos de flashcards pelo celular e compensar 1h no domingo de manhã.
* **Obstáculo:** Travar em conceitos técnicos de redes e segurança (IAM/VPC).
  * **Gatilho:** Passar mais de 30 minutos no mesmo tópico sem avançar.
  * **Plano B:** Pedir à IA uma explicação com analogias simples e resolver 5 questões focadas apenas nesse tema.

### Etapa 5: Revisão de Progresso (Habilidade 5)
* **Cenário testado:** Registro de nota 72% no Simulado #1, mas a tarefa *"Realizar Simulado Diagnóstico #1"* ainda aparecia como *Não iniciada* no Planner.
* **Retorno da IA:** A habilidade identificou a **divergência entre o registro de evidência e o status da tarefa**, recomendou atualizar o status para *Concluído* (atualizando o Rollup do objetivo) e sugeriu priorizar 1h extra em Segurança/IAM na Semana 4 antes do Simulado #2.

> ![Teste da Habilidade](./Image2.jpeg)

---

## ✅ Próximos Passos e Evoluções Futuras
* Conectar o Planner diretamente ao ChatGPT para leitura automática das tarefas sem copiar e colar.
* Integrar a base de **Rotina Semanal** com o Google Agenda para bloqueio automático de horários de estudo.
