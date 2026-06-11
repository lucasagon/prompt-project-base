# Troubleshooting — [PROJETO]

Este guia define o padrão de diagnóstico e registro de incidentes do projeto.

Antes de qualquer correção, confirme em qual camada o problema ocorre: DNS, proxy reverso, firewall, container/serviço, banco de dados ou configuração do cliente.

## Como usar este documento

1. Identifique a camada afetada (ver mapa abaixo).
2. Execute a checagem mínima da seção correspondente.
3. Se não resolver, abra um novo registro em `troubleshooting/` usando o template ao final deste arquivo.
4. Após corrigir, atualize `projects_memory.md` e, se necessário, `env.md`.

## Índice de incidentes registrados

| # | Arquivo | Resumo |
|---|---------|--------|
| — | — | Nenhum incidente registrado ainda |

## Mapa rápido de falhas

| Camada | Sintomas comuns | Onde olhar |
|--------|-----------------|------------|
| DNS | Domínio não resolve, IP errado | Registros DNS do provedor |
| Proxy reverso | 404 HTTP, timeout TCP, cert inválido | Config do proxy (Nginx/Traefik/Caddy), logs |
| Firewall | Porta aberta no container mas timeout externo | Regras de firewall do host |
| Banco de dados | Auth failed, database does not exist | Config de autenticação do banco, logs |
| Aplicação | Erro 5xx, comportamento inesperado | Logs da aplicação, variáveis de ambiente |
| Cliente | Timeout, SSL error, credencial inválida | Parâmetros de conexão, versão do driver |

## Checagens mínimas por camada

### 1) DNS e conectividade

```bash
# Verificar resolução de DNS
nslookup <dominio>

# Testar conectividade na porta esperada
nc -zv <host> <porta>
```

### 2) Proxy reverso

```bash
# Verificar logs
docker logs <container-proxy> --tail 50

# Verificar config ativa
docker exec <container-proxy> cat <caminho-config>
```

### 3) Banco de dados

```bash
# Verificar logs do banco
docker logs <container-db> --tail 50

# Testar conexão local
docker exec <container-db> <cli-do-banco> -U <usuario> -c "SELECT 1;"
```

### 4) Aplicação

```bash
# Logs da aplicação
docker logs <container-app> --tail 100

# Verificar variáveis de ambiente injetadas
docker exec <container-app> env | grep <VARIAVEL>
```

### 5) Firewall no host

```bash
# Listar regras ativas
iptables -L -n -v
ufw status verbose
```

---

## Template de registro de incidente

Copie este bloco para cada ocorrência nova em `troubleshooting/{numero}_{area}_{resumo}-{datetime}.md`:

```md
# Incidente NN — <titulo_curto>

| Campo | Valor |
|-------|-------|
| Data | YYYY-MM-DD |
| Servidor / Ambiente | <host ou ambiente afetado> |
| Serviço afetado | <nome do serviço/container> |
| Impacto | <quem/o que deixou de funcionar> |
| Status | investigando / corrigido / monitorando |

## Contexto do problema

<o que estava sendo executado, por quem, com qual objetivo>

## Sintoma relatado

<sintoma observado pelo usuário ou cliente>

## Investigação

### Hipóteses avaliadas

- [ ] DNS / resolução de domínio
- [ ] Proxy reverso (HTTP ou TCP)
- [ ] Firewall / porta bloqueada
- [ ] Banco de dados (auth, SSL, permissões)
- [ ] Configuração da aplicação (env vars, secrets)
- [ ] Configuração do cliente (driver, credencial, database)

### Evidências

<comandos executados, outputs relevantes, horários>

## Causa raiz

<explicação técnica objetiva>

## Decisão tomada

<ação escolhida para corrigir>

## Motivo técnico da decisão

<por que essa ação era a mais adequada>

## Correções aplicadas

- [ ] <item 1>
- [ ] <item 2>

## Validação pós-correção

<comandos e resultados que confirmam o fix>

## Parâmetros corretos para o cliente (se aplicável)

| Campo | Valor |
|-------|-------|
| Host | |
| Porta | |
| Database | |
| Usuário | |
| SSL | |

> Credenciais sensíveis: registrar em `env.md`, não duplicar aqui.

## Consequência prática

<resultado obtido, impacto, trade-offs>

## Prevenção / próximos passos

<o que documentar, monitorar ou automatizar para evitar recorrência>

## Referências

- `env.md`
- `projects_memory.md`
- arquivos de config relevantes: <paths>
```

---

## Convenções de nomenclatura

- Arquivos de incidente: `{numero}_{area}_{resumo}-{YYYYMMDD_HHMM}.md`
  - Exemplo: `01_db_conexao_recusada-20260101_1430.md`
- Numeração sequencial, sem reutilizar números
- Atualizar a tabela "Índice de incidentes" neste arquivo ao criar novo registro

## Referências do projeto

- [`env.md`](../env.md) — acessos, credenciais, connection strings
- [`projects_memory.md`](../projects_memory.md) — estado consolidado da infra
- [`diretrizes.md`](../diretrizes.md) — processo operacional dos agentes
