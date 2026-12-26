# 🎯 Desafio Criativo DIO — Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty

Repositório criado para a entrega do **Desafio Criativo** da trilha de **AWS CyberSecurity** da DIO.

## 📌 Sobre o desafio

O objetivo foi construir, passo a passo, um **prompt** capaz de transformar um achado (finding) do **Amazon GuardDuty** em uma investigação organizada, com:

- hipóteses;
- evidências a serem verificadas;
- sugestão de contenção;
- e uma resposta que eu consiga justificar.

A ideia central é que um bom prompt nasce de **intenção clara, contexto e instruções específicas** — e que, em segurança, uma análise que "soa confiante" mas inventa dados pode levar alguém a derrubar o recurso errado às três da manhã.

## 🧩 Como o prompt foi construído

O desafio foi dividido em três etapas, e cada uma adicionou uma peça ao prompt final:

1. **Passo 1 — Descrever o achado e quem vai ler a análise**
   - Tipo do achado, recurso afetado, severidade e janela de tempo.
   - Quem lê a resposta e qual decisão essa pessoa precisa tomar.

2. **Passo 2 — Dar contexto do ambiente, formato da resposta e limites**
   - O que o recurso faz, quem acessa, quais controles já existem e o que ainda não foi verificado.
   - Ordem fixa da resposta (do simples às hipóteses, evidências, contenção e lacunas).
   - Regras para impedir a IA de inventar dados e de concluir "falso positivo" sem evidência.

3. **Passo 3 — Unir as peças, testar nos casos difíceis e refinar**
   - Junção dos blocos anteriores em um único prompt.
   - Testes com casos ambíguos (ex.: `Policy:IAMUser/RootCredentialUsage` em migração planejada e `Recon:EC2/PortProbeUnprotectedPort` em máquina de estudo).
   - Ajuste das instruções para que a IA **pergunte** quando faltar informação, em vez de preencher lacunas.

## 📄 Arquivo entregue

- [`prompt-guardduty.md`](./prompt-guardduty.md) — prompt final preenchido, pronto para uso.

## 🧪 Cenário usado no prompt

- **Achado:** `UnauthorizedAccess:EC2/SSHBruteForce`
- **Recurso:** instância EC2 em sub-rede pública, hospedando a API de homologação de um e-commerce
- **Severidade:** 8.0 (alta)
- **Janela:** entre 02h10 e 03h40 de uma terça-feira (horário de Brasília)
- **Leitor da análise:** pessoa de plantão da infraestrutura, com boa base em Linux e iniciando em segurança na AWS
- **Decisão esperada:** derrubar o acesso à instância agora ou continuar investigando antes de agir

## ✅ O que o prompt garante

- Separação entre **evidência** e **hipótese**.
- Indicação de **onde procurar** cada evidência (ex.: CloudTrail, VPC Flow Logs, `/var/log/auth.log`).
- Contenção dividida entre **reversível** e **irreversível**.
- Proibição de inventar IDs, IPs, contas, horários ou configurações.
- Autorização explícita para a IA **perguntar** quando faltar dado.

## 🔗 Entrega

Link público do arquivo: [prompt-guardduty.md](./prompt-guardduty.md)

---

Feito como parte da trilha **AWS CyberSecurity** da [DIO](https://www.dio.me/).
