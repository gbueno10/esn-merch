# Plano: Hermes + Claude compartilhando as mesmas Skills e MCPs

> VPS solo (só você usa). Dois agentes na mesma máquina: **Claude Code** e
> **Hermes Agent** (Nous Research). Objetivo: os dois usarem **sempre** as
> mesmas skills e os mesmos MCP servers, sem manutenção chata.

---

## 1. A decisão (e por quê)

Três escolhas, cada uma resolvendo um problema diferente:

| Peça | Escolha | Por quê |
|------|---------|---------|
| **Skills** | Pasta única + **symlink** | Mesmo arquivo físico visto pelos dois → impossível ficarem diferentes. Hermes usa o padrão `agentskills.io` (`SKILL.md`), o mesmo do Claude → portável direto. |
| **MCPs** | Lista canônica em git + `sync.sh` | Cada agente guarda MCP no próprio config; o script reescreve esse pedaço a partir de uma fonte única. |
| **Estar atualizado / histórico** | **git** | `git pull` traz a versão nova; histórico permite voltar atrás. |
| **Como os MCP servers rodam** | **stdio** (não container) | Server stdio é ligado pelo próprio agente, sob demanda. Sem processo pra cuidar, sem porta, sem RAM reservada 24/7. |

### Por que NÃO container (no seu caso)

Container resolve **escala** e **isolamento**: muita gente batendo junto, deploy
reproduzível, separar permissões. **Solo, na sua própria VPS, você não tem
esses problemas** — container só adicionaria custo (RAM reservada o tempo todo,
mais infra pra manter no ar, mais coisa pra quebrar).

Ter **dois agentes não é motivo** pra container. O gatilho real é o *server* ser
**caro de duplicar**, não o número de agentes. Veja a seção 6 — a exceção.

**Regra de bolso: stdio por padrão, container só por exceção justificada.**

---

## 2. Estrutura final

```
/opt/agent-shared/              ← repositório git = fonte de verdade
├── mcp/
│   └── servers.json            ← lista canônica de MCP servers (formato MCP)
├── skills/                     ← skills em SKILL.md (serve para os dois)
│   ├── minha-skill-1/
│   │   └── SKILL.md
│   └── minha-skill-2/
│       └── SKILL.md
└── sync.sh                     ← injeta os MCPs nos dois configs + valida

# Symlinks (criados uma vez):
~/.claude/skills   ->  /opt/agent-shared/skills
<config-hermes>/skills  ->  /opt/agent-shared/skills
```

---

## 3. Passo 0 — Descobrir os caminhos reais (rodar na VPS)

Antes de mexer em qualquer coisa, confirme onde cada agente lê hoje. **Não
chute** — rode isto e anote a saída:

```bash
# Claude Code
ls -la ~/.claude/skills 2>/dev/null
ls -la ~/.claude.json   2>/dev/null
claude mcp list 2>/dev/null

# Hermes Agent — descobrir a pasta de config e o arquivo
ls -la ~/.hermes ~/.config/hermes 2>/dev/null
find ~ -maxdepth 3 -iname '*hermes*' -name '*.json' 2>/dev/null
# Procurar onde o Hermes guarda MCP e skills:
find ~ -maxdepth 4 -ipath '*hermes*' \( -iname 'skills' -o -iname '*.json' \) 2>/dev/null
```

Você precisa sair daqui com **3 informações**:

1. Arquivo de config do Claude → provavelmente `~/.claude.json`
2. Arquivo de config do Hermes e **a chave** onde ele lista MCP
   (`mcpServers`? `mcp_servers`? aninhado?)
3. Pasta de skills de cada um

> ⚠️ O `sync.sh` abaixo assume `~/.hermes/config.json` com a chave
> `mcpServers`. **Ajuste** as variáveis no topo do script conforme o que o
> Passo 0 revelar.

---

## 4. Passo a passo da implementação

### Passo 1 — Criar a fonte de verdade

```bash
sudo mkdir -p /opt/agent-shared/{mcp,skills}
sudo chown -R "$USER":"$USER" /opt/agent-shared
cd /opt/agent-shared
git init
```

### Passo 2 — Mover as skills existentes para lá e symlinkar

```bash
# Se o Claude já tem skills, move para a pasta compartilhada:
if [ -d ~/.claude/skills ] && [ ! -L ~/.claude/skills ]; then
  cp -a ~/.claude/skills/. /opt/agent-shared/skills/
  mv ~/.claude/skills ~/.claude/skills.bak   # backup, não apaga
fi
ln -s /opt/agent-shared/skills ~/.claude/skills

# Mesmo para o Hermes (troque <config-hermes> pelo caminho do Passo 0):
# cp -a <config-hermes>/skills/. /opt/agent-shared/skills/   # se já tiver
# mv <config-hermes>/skills <config-hermes>/skills.bak
ln -s /opt/agent-shared/skills <config-hermes>/skills
```

A partir de agora, **editar uma skill em `/opt/agent-shared/skills/` vale para
os dois na hora** — é o mesmo arquivo físico.

### Passo 3 — Definir os MCP servers (canônico)

`/opt/agent-shared/mcp/servers.json` — comece com alguns úteis em **stdio**:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/SEU_USER"]
    },
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "/opt/agent-shared"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxx" }
    }
  }
}
```

### Passo 4 — O `sync.sh`

`/opt/agent-shared/sync.sh` (requer `jq` — `sudo apt install jq`):

```bash
#!/usr/bin/env bash
set -euo pipefail

# >>> AJUSTAR conforme o Passo 0 <<<
SHARED="/opt/agent-shared"
SERVERS="$SHARED/mcp/servers.json"
CLAUDE_CONFIG="$HOME/.claude.json"
HERMES_CONFIG="$HOME/.hermes/config.json"   # confirmar caminho
HERMES_KEY="mcpServers"                      # confirmar a chave (pode ser mcp_servers)
# <<<

inject() {  # $1 = arquivo de config destino, $2 = chave
  local cfg="$1" key="$2" tmp
  [ -f "$cfg" ] || echo '{}' > "$cfg"        # cria vazio se não existir
  tmp="$(mktemp)"
  jq --slurpfile s "$SERVERS" \
     ".${key} = \$s[0].mcpServers" "$cfg" > "$tmp"
  mv "$tmp" "$cfg"
  echo "  ok: $cfg (.$key)"
}

echo "Sincronizando MCPs a partir de $SERVERS"
inject "$CLAUDE_CONFIG" "mcpServers"
inject "$HERMES_CONFIG" "$HERMES_KEY"

echo "Validando (Claude):"
claude mcp list || true
echo "Pronto. (Se um agente já estava aberto, reinicie-o para recarregar.)"
```

```bash
chmod +x /opt/agent-shared/sync.sh
```

### Passo 5 — Commit e primeira sincronização

```bash
cd /opt/agent-shared
echo "*.bak" > .gitignore
git add -A
git commit -m "fonte de verdade: skills + MCPs compartilhados"
./sync.sh
```

> Opcional: `git remote add origin <seu-repo>` + `git push -u origin main`
> para ter backup remoto e poder editar de outra máquina.

---

## 5. Rotina do dia a dia

Sempre que mudar uma skill ou um MCP:

```bash
cd /opt/agent-shared
# (edite skills/ ou mcp/servers.json)
git add -A && git commit -m "muda X"
./sync.sh          # só necessário se mexeu em MCPs; skills são automáticas via symlink
```

Se editou em outra máquina e quer trazer pra VPS:

```bash
cd /opt/agent-shared && git pull && ./sync.sh
```

### Automação opcional (não obrigatório)

`git pull` + `sync.sh` automático após cada push, via systemd timer:

```ini
# ~/.config/systemd/user/agent-sync.service
[Service]
Type=oneshot
ExecStart=/bin/bash -c 'cd /opt/agent-shared && git pull --ff-only && ./sync.sh'
```
```ini
# ~/.config/systemd/user/agent-sync.timer
[Timer]
OnUnitActiveSec=10min
[Install]
WantedBy=timers.target
```
```bash
systemctl --user enable --now agent-sync.timer
```

---

## 6. A exceção: quando (e só quando) containerizar um MCP

Promova **um server específico** para serviço/container **se** ele:

- demora visivelmente para iniciar toda vez, **ou**
- carrega muita memória e te incomoda ver duplicado (Claude + Hermes), **ou**
- precisa de **estado vivo compartilhado** entre os dois (ex: a mesma sessão
  de navegador headless).

Aí, e só aí, esse server vira HTTP e os dois apontam para a mesma URL:

```json
{
  "mcpServers": {
    "navegador": { "type": "http", "url": "http://localhost:8931/mcp" }
  }
}
```

E você o mantém no ar com systemd ou docker. **O resto continua stdio.** É um
modelo híbrido — não precisa escolher tudo-ou-nada.

---

## 7. Checklist

- [ ] Passo 0: caminhos reais de Claude e Hermes confirmados
- [ ] `/opt/agent-shared` criado como repo git
- [ ] Skills movidas para `skills/` + symlinks nos dois agentes (com `.bak`)
- [ ] `mcp/servers.json` com os MCPs em stdio
- [ ] `sync.sh` ajustado (config + chave do Hermes) e rodado
- [ ] `claude mcp list` mostra os servers; Hermes idem
- [ ] (Opcional) remote git para backup
- [ ] (Opcional) timer de auto-sync
