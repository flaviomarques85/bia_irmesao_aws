# Projeto BIA — uso com Kiro CLI

Este repositório traz o agente **BIA** (DevOps/AWS) pronto para uso com o Kiro CLI, permitindo diagnósticos e automações diretamente no terminal.

## Objetivo

Usar o Kiro CLI para trabalhar com o agente **BIA** e acelerar tarefas de DevOps, troubleshooting e infraestrutura do projeto.

## Requisitos

- macOS ou Linux
- Kiro CLI instalado

Instalação do Kiro CLI:

```bash
curl -fsSL https://cli.kiro.dev/install | bash
```

Verifique a instalação:

```bash
kiro-cli version
```

## Como usar o agente BIA

1. Entre no repositório:

```bash
cd /Users/digital/Documents/bia_irmesao_aws
```

2. Inicie o Kiro CLI:

```bash
kiro-cli chat
```

3. Use o agente **bia** na sessão.

O agente está definido em `.kiro/agents/bia.json`. O Kiro CLI suporta agentes customizados e reaproveita a configuração `.kiro` do projeto (steering files e MCP), então o agente pode ser usado dentro da sessão.

## O que o agente BIA faz

- Diagnóstico de falhas em infraestrutura AWS
- Análise de performance, rede, IAM e escalabilidade
- Sugestões de correção e melhorias preventivas
- Passos de validação via AWS CLI

## Exemplos de prompts

- "Revise `deploy-ecs.sh` e aponte riscos de produção."
- "Faça um checklist de validação para rollback em ECS."
- "Sugira melhorias de segurança para o fluxo de deploy."
- "Analise o `buildspec.yml` e proponha otimizações."

## Arquivos importantes

- `.kiro/agents/bia.json` — definição do agente BIA
- `AmazonQ.md` — metodologia e escopo de diagnóstico do agente
- `deploy-ecs.sh` / `deploy-simple.sh` / `rollback-simple.sh` — scripts operacionais
- `buildspec.yml` — pipeline de build

## Outros comandos úteis

Rodar migrations dentro do container:

```bash
docker compose exec server bash -c 'npx sequelize db:migrate'
```
