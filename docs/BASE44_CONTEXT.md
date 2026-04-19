# ROTA CRM CONTÁBIL — CONTEXTO OFICIAL

## ARQUITETURA

Sistema SaaS multi-tenant.

Blocos congelados:
- Bloco 1: Estrutura Base
- Bloco 2: Tenant
- Bloco 3: User

NÃO podem ser alterados.

## REGRAS OBRIGATÓRIAS

- Toda entidade deve usar tenant_id
- NÃO recriar entidades existentes
- NÃO remover campos existentes
- NÃO misturar com CRM de vendas
- AuthContext deve carregar o User da aplicação, não apenas o auth user

## PADRÃO DE CRIAÇÃO

Sempre usar:

const { user } = useAuth();

await base44.entities.Entity.create({
  ...data,
  tenant_id: user?.tenant_id
});

## PROBLEMAS ATUAIS

1. tenant_id undefined ao salvar
2. botão "Novo Cliente" não salva
3. botão "Nova Empresa" não salva

## OBJETIVO ATUAL

Corrigir fluxo de criação garantindo:
- tenant_id válido
- persistência no banco
- funcionamento dos botões
