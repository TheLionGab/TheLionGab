# Gabriel Vesz

Fundador da Lion em Cuiabá, Mato Grosso. Construo apps de agronegócio com React Native, Expo e Supabase.

_Founder of Lion (Cuiabá, Mato Grosso, Brazil). I build agribusiness apps with React Native, Expo and Supabase._

Formado em Agronegócio pela UNINTER. Experiência em venda técnica de soja, milho e algodão no Mato Grosso.

## Produtos

- **[Pulso do Campo](https://pulsodocampo.com.br)** — app de agronegócio na App Store (developer: Gabriel Vesz). Em produção, com RAG sobre um corpus agronômico: na primeira avaliação fixa de 19 perguntas (15/10/2026), 18 de 19 passaram (0,947), sem violações de dose, produto ou marca.
- **Belo Brasil Insumos** — app de estoque de insumos e aplicações por talhão.
- **Sistema Disciplinar Pantanal** — sistema em produção, com 13.814 alunos reais.

O código desses produtos fica em repositórios privados. O trabalho público está abaixo.

## Trabalho público

- [pulso-conteudo](https://github.com/TheLionGab/pulso-conteudo) — vídeos, peças e material de divulgação do Pulso do Campo.
- [whatsapp-gateway-express](https://github.com/TheLionGab/whatsapp-gateway-express) — gateway da WhatsApp Cloud API em Express e TypeScript (Node 22, Zod, webhooks assinados, modo dry-run, Vitest + Supertest, 14 testes).
- [whatsapp-gateway-nestjs](https://github.com/TheLionGab/whatsapp-gateway-nestjs) — o mesmo serviço em NestJS (guards, pipe Zod, 23 testes; `npm audit` no CI). Não é um produto novo, é a portagem do projeto Express. Demonstração: [whatsapp-cloud-api-nestjs.vercel.app](https://whatsapp-cloud-api-nestjs.vercel.app).
- [agent-merge-guard](https://github.com/TheLionGab/agent-merge-guard) — regras determinísticas para merge de PRs criadas por agentes (allowlist de caminhos, SHA único, CI). O agente só lê; a decisão de merge é uma função determinística, e texto não confiável entra como dado. 21 testes, inclusive por mutação.
- [deterministic-answer-grader](https://github.com/TheLionGab/deterministic-answer-grader) — avaliador offline em Deno/TypeScript para respostas de LLM (regras versionadas, falhas de segurança explícitas, fixture de 19 casos; 18 de 19 / 0,947 numa execução de produção).

## Como o trabalho com agentes é feito

Um pipeline de issue para PR: a issue é implementada por um agente num worktree isolado; a PR fica em rascunho até os checks do próprio repo passarem. Um revisor só-leitura avalia o diff num commit fixo, e o merge só acontece com CI verde e essa aprovação, preso àquele commit. PRs que tocam caminhos sensíveis (banco, auth, pagamentos, CI, regras de agente) saem do merge automático e esperam uma sessão comigo.

Há também um fluxo que encontra problemas, tem um cético tentando refutar cada achado, ranqueia e abre PRs. Rodadas de revisão de segurança já fecharam falhas reais (por exemplo uma corrida entre a leitura do status do CI e o SHA do commit).

## Como os repositórios públicos são mantidos

Cada repo roda CI em toda PR com token só-leitura, Actions fixadas por SHA, timeout de 10 minutos e Dependabot. A branch `main` só muda por pull request com CI verde.

## Stack

TypeScript, React Native, Expo, Supabase/Postgres (RLS, pgvector), Next.js, NestJS, Node.js, Express, Zod, Vitest, Vercel, GitHub Actions.

## Contato

- LinkedIn: [liongabdev](https://www.linkedin.com/in/liongabdev/)
- Instagram: [gabrielsfreddo](https://www.instagram.com/gabrielsfreddo/) · [gabrielvesz](https://www.instagram.com/gabrielvesz/)

## Stats

Os cartões abaixo leem só o que é público no GitHub.

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=TheLionGab&show_icons=true&theme=transparent&hide_title=true&count_private=false)](https://github.com/TheLionGab)
[![Top langs](https://github-readme-stats.vercel.app/api/top-langs/?username=TheLionGab&layout=compact&theme=transparent&count_private=false)](https://github.com/TheLionGab)
