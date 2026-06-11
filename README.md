# prompt-project-base

Estrutura base de arquivos para projetos que utilizam agentes de IA com prompt.

Copie este repositório como ponto de partida para qualquer novo projeto. Ele fornece:
- Fonte única de verdade para diretrizes de todos os agentes
- Templates de memória, ambiente, runbooks e troubleshooting
- Estrutura de pastas padrão (`docs/`, `runbooks/`, `troubleshooting/`)

---

## Como replicar para um novo projeto

1. **Copie a pasta** (ou clone o repositório) para o diretório do novo projeto.

2. **Crie um repositório Git** para o projeto e registre a URL em `env.md` (campo `REPO_GIT`).

3. **Preencha `env.md`** com as informações de ambiente (servidores, portas, acessos).

4. **Preencha `prompts_location.md`** com os caminhos locais onde cada agente salva suas sessões.

5. **Crie os symlinks** dos arquivos de entrada dos agentes apontando para `diretrizes.md`:
   ```bash
   ln -sf diretrizes.md CLAUDE.md
   ln -sf diretrizes.md AGENTS.md
   ln -sf diretrizes.md GEMINI.md
   ```
   > Para Cursor, o arquivo `.cursor/rules/diretrizes.mdc` já instrui o agente a ler `diretrizes.md`.

6. **Configure o `.gitignore`** — os arquivos `env.md`, `projects_memory.md` e `prompts_location.md` já estão listados; adicione outros conforme necessário.

7. **Reinicie o agente** para carregar os novos arquivos de diretrizes.

---

## Estrutura de arquivos

```
.
├── README.md               # Este arquivo
├── .gitignore              # Ignora arquivos sensíveis/locais
├── CLAUDE.md               # Entrada para Claude — symlink para diretrizes.md
├── AGENTS.md               # Entrada para Codex — symlink para diretrizes.md
├── GEMINI.md               # Entrada para Gemini CLI — symlink para diretrizes.md
├── .cursor/
│   └── rules/
│       └── diretrizes.mdc  # Entrada para Cursor
├── diretrizes.md           # Fonte única de verdade para todos os agentes
├── env.md                  # Template de ambiente (servidores, portas, acessos)
├── plan.md                 # Template de plano de projeto
├── projects_memory.md      # Memória consolidada do projeto (não versionar)
├── prompts_location.md     # Caminhos das sessões de cada agente (não versionar)
├── docs/
│   └── plans/              # Planos gerados pelo agente durante o projeto
├── runbooks/
│   └── RUNBOOKS.md         # Template de runbook operacional
└── troubleshooting/
    └── TROUBLESHOOTING.md  # Template e índice de incidentes
```

### Propósito de cada arquivo

| Arquivo | Propósito |
|---------|-----------|
| `diretrizes.md` | Regras operacionais para todos os agentes. **Não duplicar.** |
| `env.md` | Dados de ambiente: IPs, portas, SSH, banco, CI/CD. Não versionar. |
| `projects_memory.md` | Estado atual consolidado do projeto. Atualizado após cada mudança. Não versionar. |
| `prompts_location.md` | Caminhos locais das sessões de cada agente. Não versionar. |
| `plan.md` | Template para planos de implementação. Copiar para `docs/plans/` ao usar. |
| `runbooks/RUNBOOKS.md` | Template para runbooks operacionais. |
| `troubleshooting/TROUBLESHOOTING.md` | Template e índice de incidentes. |

---

## Controle de versão das diretrizes

O arquivo `diretrizes.md` é versionado no repositório original:
`https://github.com/efizion/project_base`

O agente deve verificar via SSH se está usando a versão mais recente ao ler as diretrizes pela primeira vez.
