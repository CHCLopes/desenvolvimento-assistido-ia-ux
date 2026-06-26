# Engenharia de Software Aumentada por IA: Otimização de Performance e Motores Contextuais

## 1. Contexto e Objetivos

Este Caderno Temático, estruturado com o suporte do **NotebookLM**, investiga a evolução arquitetural de sistemas e o desenvolvimento de motores contextuais através de metodologias de **Desenvolvimento Assistido por IA** e **Programação Orientada a Intenção**.

A documentação está fundamentada em dois estudos de caso práticos que demonstram a versatilidade da IA na automação e otimização de software:
1. **Sk8-Genius:** A migração crítica de um motor de lógica legado em JavaScript Vanilla para um ecossistema de alta performance em React + TypeScript.
2. **Narrador Digital (Vampiro: A Máscara):** O desenvolvimento de um assistente inteligente contextualizado para atuar como narrador (*Storyteller*) de RPG, operando sob regras rígidas do sistema Storyteller, manutenção de tom narrativo gótico-punk e consistência de lore.

### Objetivos de Estudo:
* **Avaliação Crítica de IA:** Analisar a precisão de agentes de IA na resolução de gargalos de renderização (alcançando 60 FPS com `React.memo`) e na manutenção de regras restritivas em sistemas de RPG complexos.
* **Padrões de Engenharia de Prompt:** Estabelecer diretrizes corporativas e prompts reutilizáveis para guiar modelos de linguagem tanto em engenharia reversa/refatoração quanto em geração de conteúdo altamente contextualizado.
* **Governança Técnica:** Evidenciar o papel do desenvolvedor como Tech Lead ao auditar, restringir e refinar lógicas automatizadas.

---

## 2. Curadoria de Fontes

Para alimentar a base de conhecimento do NotebookLM e mitigar alucinações nas respostas, foi realizada a curadoria e o upload das seguintes fontes de dados:

1. **Memorial Descritivo do Sk8-Genius (Texto/Markdown):** Detalhamento da migração de código, uso de ganchos personalizados (*Custom Hooks*) e otimização de áudio de baixa latência via *Web Audio API*.
2. **Guia de Regras Core e Ambientação (Vampiro: A Máscara):** Recortes técnicos sobre mecânicas do sistema Storyteller (parada de dados, sucessos, falhas críticas, mecânica de Fome) e diretrizes de atmosfera narrativa.
3. **Documentação de Web Performance (MDN Web Docs):** Referências sobre ciclos de pintura do navegador (*Repaints/Reflows*) e estratégias de *memoization* aplicadas à interface do usuário.

---

## 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Esta seção documenta a evolução dos prompts utilizados durante os projetos, evidenciando as dificuldades técnicas encontradas e as soluções aplicadas.

### Cenário 1: Otimização do Sk8-Genius (Performance)
* **Prompt Inicial (Baixa Eficiência):** *"Como melhorar a performance de renderização em um componente React?"*
  * *Resultado:* Retornou soluções genéricas que não isolavam o estado da matriz lógica da aplicação.
* **Prompt Refinado (Abordagem de Engenharia):** *"Atuando como especialista em performance de renderização no React e TypeScript, analise o comportamento de um painel de controle visual. Proponha uma estratégia de memoization usando React.memo para isolar atualizações de estado na matriz de sequência lógica, garantindo 60 FPS constantes."*
* **Cicatriz & Resolução:** A IA sugeriu inicialmente o carregamento e execução de arquivos de áudio estáticos (`.mp3`), o que gerava latência na interação em tempo real. A solução foi intervir tecnicamente e instruir o modelo a implementar osciladores dinâmicos através da *Web Audio API* nativa do navegador, reduzindo a latência a zero.

### Cenário 2: Motor do Narrador (Consistência Contextual)
* **Prompt Inicial (Abordagem Comum):** *"Atue como um narrador de RPG de Vampiro a Máscara e crie uma cena."*
  * *Resultado:* O modelo gerava descrições genéricas de fantasia, esquecia-se das regras de dados do sistema e perdia o tom sombrio característico da propriedade intelectual.
* **Prompt Refinado (Abordagem Baseada em Restrições):** *"Atue como um Narrador (Storyteller) especializado na 5ª Edição de Vampiro: A Máscara. Suas saídas devem seguir rigorosamente o estilo gótico-punk, focando em dilemas morais e horror pessoal. Nunca ignore o sistema de regras: ao solicitar um teste ao jogador, defina a Dificuldade (Dificuldade 2 a 5) e a combinação de Atributo + Habilidade adequada. Limite suas descrições a no máximo dois parágrafos para manter a dinamicidade do jogo."*
* **Cicatriz & Resolução:** O modelo frequentemente "alucinava" misturando mecânicas de outros sistemas de RPG (como D&D). Foi necessário aplicar técnicas de *Few-Shot Prompting*, inserindo exemplos reais de turnos e testes de Vampiro na base do NotebookLM para moldar o comportamento e blindar o escopo do assistente.

---

## 4. Miniguia de Estudo (Entrega Final)

### Resumos Estruturados do Assunto
* **Desenvolvimento Assistido na Prática:** O uso de IA como copiloto arquitetural exige barreiras sanitárias rígidas (testes em *sandbox*). O desenvolvedor dita o design pattern; a IA acelera a escrita sintática.
* **Motores Narrativos Baseados em Regras:** Para que uma IA mantenha fidelidade a universos e sistemas proprietários, o contexto fornecido (*grounding*) deve conter a árvore de regras explícita, penalizando desvios com instruções de exclusão no prompt.

### Glossário Conceitual
* **Programação Orientada a Intenção:** Abordagem técnica onde a especificação e as restrições são geridas pelo desenvolvedor, enquanto a implementação mecânica é acelerada por modelos preditivos.
* **Web Audio API:** API de alto nível do ecossistema web que permite sintetizar e manipular áudio diretamente no navegador com precisão milimétrica de tempo.
* **System Grounding (Ancoragem):** Técnica de fornecer uma base de documentos específicos (como regras de RPG) para limitar o escopo de atuação de uma IA generativa, evitando desvios conceituais.

### Prompts Reutilizáveis para Revisão Técnica
```text
[Refatoração] Analise o seguinte bloco de código JavaScript Vanilla e converta-o para componentes React funcionais fortemente tipados com TypeScript, aplicando o princípio de responsabilidade única (SOLID).
