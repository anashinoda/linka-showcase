# Linka — Sua vida mais leve

Aplicativo brasileiro para organizar rotina, finanças e tarefas da casa, sozinha ou a dois.

**Versão ao vivo:** https://linka-leve.vercel.app
**Android:** em teste fechado na Google Play Store

> Vitrine pública do projeto. O código-fonte do Linka é privado.

## O que o Linka faz

- **Modo Solo:** rotina, finanças e tarefas para uma pessoa.
- **Modo Casal:** sincronização em tempo real entre duas pessoas, com controle por casal.
- **Leitura de fatura com IA:** envia a fatura do cartão (PDF ou imagem) e a IA extrai os lançamentos, sem digitação manual.
- **Contas e lembretes:** contas a pagar, vencimentos e notificações.
- **Finanças:** cartões, compras parceladas e faturas mensais.
- **Rotina e casa:** tarefas, eventos e organização do dia a dia.

## Stack

- **Front-end:** Next.js 15 (App Router), React 19, TypeScript 5
- **Back-end / dados:** Supabase — PostgreSQL, Auth, Realtime e Row Level Security
- **IA:** Vercel AI SDK com Gemini e GPT-4o, saída estruturada e validada
- **Mobile:** PWA mobile-first + Capacitor 8 para Android
- **Deploy:** Vercel

## Segurança e privacidade

- Acesso isolado por casal, com Row Level Security no banco de dados.
- Dados sensíveis do cofre com criptografia no lado do cliente.
- Faturas processadas por IA apenas para extração dos lançamentos.

## Quem construiu

**Ana Clara Britto Vieira** — Desenvolvedora Full Stack | AI Builder
- GitHub: https://github.com/anashinoda
- LinkedIn: https://www.linkedin.com/in/anaclarabvieira

## Status

Em desenvolvimento ativo, com teste fechado no Android e melhorias contínuas de segurança, testes e usabilidade.
