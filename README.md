# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha estudantes em sua jornada de estudos. Ele conhece as experiências da DIO e ajuda a estudar, praticar e planejar a carreira.

Este projeto inclui uma especialização educacional em **Segurança da Informação e Cibersegurança**, por meio da Skill de Análise de Vulnerabilidades.

---

## ✨ Especialização desenvolvida

### 🔐 Análise de Vulnerabilidades (Vulnerability Assessment)

A Skill de Análise de Vulnerabilidades amplia as capacidades do DIO Agent para orientar estudantes no aprendizado de segurança digital.

Seu objetivo é ensinar a identificar, compreender, classificar e mitigar possíveis vulnerabilidades em ambientes próprios, autorizados e laboratórios educacionais.

**Principais funcionalidades:**

- Explicar conceitos de vulnerabilidades e riscos.
- Orientar verificações defensivas iniciais.
- Apresentar ferramentas utilizadas em segurança da informação.
- Explicar classificação de riscos e medidas de mitigação.
- Incentivar a documentação dos resultados.
- Promover o uso responsável das ferramentas de segurança.

**Princípios de segurança:**

- Priorizar ambientes próprios ou com autorização explícita.
- Não presumir que exista uma vulnerabilidade.
- Não executar testes sem autorização.
- Explicar os procedimentos em linguagem acessível.
- Priorizar prevenção, proteção e correção.

---

## 🧩 Skills do agente

| Skill | Para que serve |
|---|---|
| Plano de estudos | Organiza o aprendizado e os objetivos. |
| Destravar desafio | Ajuda a resolver desafios sem entregar respostas prontas. |
| Explicar conceito | Explica conceitos com exemplos simples. |
| Pesquisa na web | Busca informações atuais e verificáveis. |
| Revisão de portfólio | Analisa portfólio e GitHub. |
| Caminho AI Builder | Orienta a jornada na Carreira AI Builder. |
| Análise de vulnerabilidades | Orienta o aprendizado em segurança defensiva e avaliação de vulnerabilidades. |

---

## 📂 Arquivos desenvolvidos e modificados

- `AGENTS.md` — integração da nova Skill e especialização em Segurança Defensiva.
- `skills/vulnerability-assessment/SKILL.MD` — instruções e metodologia da Skill.
- `skills/vulnerability-assessment/README.MD` — documentação e apresentação da Skill.
- `docs/evidencias/` — capturas de tela que documentam a implementação e os testes.

---

## 🧪 Testes realizados

Foi realizado um teste de funcionamento do DIO Agent no ambiente Hermes.

O cenário apresentado foi o de um servidor próprio de laboratório, utilizado para hospedar um site de teste, com acesso administrativo por SSH.

O agente foi solicitado a atuar como mentor educacional, identificando informações que ainda precisavam ser descobertas e apresentando três primeiras verificações defensivas.

**Resultado observado:**

- O agente compreendeu o contexto apresentado.
- Orientou o estudante em linguagem acessível.
- Priorizou verificações defensivas.
- Não presumiu a existência de vulnerabilidades.
- Não executou ações ou testes no servidor.

**Limitação do teste:** a atividade validou a orientação educacional do agente. Não foi realizada uma análise técnica remota do servidor.

---

## 📸 Evidências do projeto

As capturas de tela estão disponíveis em `docs/evidencias/`:

1. `01-skill-vulnerability-assessment.png.png` — criação da Skill.
2. `02-agents-integracao-skill.png.png` — integração no AGENTS.md.
3. `03-teste-hermes-mentor-seguranca.png.png` — teste do agente no Hermes.

---

## 🚀 Como utilizar

1. Instale um harness compatível, como Hermes.
2. Abra a pasta do projeto que contém o arquivo `AGENTS.md`.
3. Inicie uma conversa com o agente.
4. Apresente sua dúvida ou cenário de aprendizado.
5. Para segurança defensiva, solicite orientação sobre ambientes próprios ou autorizados.

Exemplo de prompt:

```text
Tenho um servidor próprio de laboratório e quero aprender
Segurança da Informação.

Sou iniciante. Oriente-me como mentor:
- Explique o que precisamos descobrir.
- Apresente verificações defensivas iniciais.
- Explique o motivo de cada verificação.
- Não presuma que exista uma vulnerabilidade.
- Não execute nenhuma ação sem autorização.
```

---

## 📚 Referências

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [CVE](https://www.cve.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

## 🎯 Objetivo do projeto

Desenvolver uma especialização educacional em Segurança da Informação para o DIO Agent, ampliando sua capacidade de orientar estudantes no aprendizado de avaliação de vulnerabilidades, segurança defensiva e uso responsável de ferramentas.

**Projeto desenvolvido como atividade prática de aprendizado na DIO.**
