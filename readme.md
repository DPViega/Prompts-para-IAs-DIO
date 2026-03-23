# 🧩 Meu Copiloto Customizado (Ask, Edit, Plan, Agent e Study)

![DIO](https://img.shields.io/badge/DIO-Bootcamp_Node.js-ff2d55)
![IA](https://img.shields.io/badge/IA-Assistente_Inteligente-blue)
![Prompt](https://img.shields.io/badge/Skill-Prompt_Engineering-yellow)
![Perfil](https://img.shields.io/badge/Perfil-Front--End_evolutindo_para_Full--Stack-success)

> **🚀 Missão DIO:** Este repositório nasceu de um desafio prático da **DIO (Digital Innovation One)**. O objetivo base era explorar o uso de Inteligência Artificial como um "Copiloto" (Pair Programming) no dia a dia.
> 
> **👨‍💻 O Toque Pessoal:** Além de finalizar o desafio, adaptei toda a arquitetura de *prompts* para refletir a minha stack e o meu perfil técnico. Como um Desenvolvedor Front-End focado em dominar o ecossistema Full-Stack, este Copiloto foi parametrizado com minhas ferramentas diárias (React, Node, Tailwind, SQL, Python) e instruído com foco de estudo nas tecnologias onde estou me aprofundando (Next.js e Flutter).

O Copiloto oferece diferentes **modos de interação** para você decidir como a Inteligência Artificial vai atuar: desde **tirar dúvidas sem tocar no projeto**, até **planejar arquitetura de features** ou **delegar mudanças complexas** de código de forma autônoma. O resultado é ganho massivo de velocidade sem perder o controle da qualidade.

---

# ❓ Ask
O modo **Ask** é para fazer perguntas e entender coisas, **sem alterar seu código**. Você pode perguntar sobre um arquivo específico, um erro, uma função, uma stack trace ou até conceitos gerais.

O Copiloto lê o contexto do projeto (arquivos abertos, seleção, etc.) e responde como um **“mentor técnico”**, explicando o que está acontecendo e por quê. **Ele não modifica nada** — só analisa e explica.

📄 **Prompt:** [prompts/prompt-ask.md](prompts/prompt-ask.md)

---

# ✏️ Edit
O modo **Edit** serve para **alterar código existente**. Você seleciona um trecho (ou um arquivo inteiro), descreve o que quer mudar, e o Copiloto aplica a modificação diretamente.

Ideal para:
- refactors
- ajustes de lógica
- melhoria de performance
- mudança de estilo
- conversão de linguagem
- adicionar logs
- tratar erros

Aqui o foco é: **“pegue isso que já existe e transforme”**.

📄 **Prompt:** [prompts/prompt-edit.md](prompts/prompt-edit.md)

---

# 🧭 Plan
Quando você pede algo mais complexo, o Copiloto pode entrar em um modo de **planejamento**, onde ele **pensa e descreve os passos antes de sair codando**.

Ele:
- divide o problema em etapas
- explica o que vai fazer
- só depois executa

Isso é muito útil para **mudanças grandes**, **novas features** ou quando você quer **validar a abordagem** antes de mexer no código.

📄 **Prompt:** [prompts/prompt-plan.md](prompts/prompt-plan.md)

---

# 🤖 Agent
O **Agent** é o modo mais “autônomo”. Ele pode **navegar pelo projeto**, **criar arquivos**, **modificar múltiplos pontos** e **manter contexto entre passos**, como se fosse um dev júnior trabalhando com você.

Você dá um objetivo (ex.: “implemente login com JWT”) e ele decide o que precisa ser feito em vários arquivos para chegar lá.

📄 **Prompt:** [prompts/prompt-agent.md](prompts/prompt-agent.md)

---

# 📚 Study
O modo **Study** é focado em **aprendizado ativo**, não só em chegar à resposta ou ao código final.

Em vez de simplesmente explicar ou executar, ele:
- ensina e guia o raciocínio
- destaca conceitos e trade-offs
- faz perguntas reflexivas
- avança em progressão gradual de dificuldade

Funciona quase como um **tutor particular**.

📄 **Prompt:** [prompts/prompt-study.md](prompts/prompt-study.md)

---

# 🧠 Resumo Mental Rápido
- **Ask** → Entender, solucionar bugs e diagnosticar  
- **Plan** → Arquitetar e planejar antes de codar  
- **Edit** → Refatorar e mudar código pontual  
- **Agent** → Executar fluxos e features completas com autonomia  
- **Study** → Aprender conceitos novos (como Next.js ou Flutter) guiado ativamente por IA  

---
*Feito com 💡, muito código e foco em **Prompt Engineering** durante atividade da DIO.*
