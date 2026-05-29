# ander-hub

Skills, plugins, subagents e pets do [Anderson Melo](https://ander.codes) — pra usar em qualquer harness de agente: **Claude Code, Cowork, Codex (CLI/Desktop), Codex Pets e Hermes**.

Vitrine navegável: **https://ander.codes/hub**

## Conteúdo

| Item | Tipo | Funciona com |
|------|------|--------------|
| `architecture-map` | skill | Claude Code · Cowork |
| `create-infographic` | skill | Claude Code · Cowork |
| `juca` | pet | Codex Pets |

## Instalar

### Claude Code / Cowork (marketplace — um clique)
```
/plugin marketplace add andermelo/ander-hub
/plugin install architecture-map@ander-hub
/plugin install create-infographic@ander-hub
```
Fallback manual (skill avulsa): copie a pasta da skill pra `~/.claude/skills/<id>/`.

### Codex CLI / Desktop
```
mkdir -p ~/.codex/skills/<id>
cp -R ./plugins/<id>/skills/<id>/. ~/.codex/skills/<id>/
```
O Codex autodescobre tudo em `~/.codex/skills/`. Reinicie o Codex pra registrar.

### Codex Pets
```
mkdir -p ~/.codex/pets/juca
cp ./pets/juca/pet.json ./pets/juca/spritesheet.webp ~/.codex/pets/juca/
```
Ative em `/pet` ou Settings → Appearance → Pet.

### Hermes
Sem install direto: use o `SKILL.md` como referência e registre a capability na config/API do seu agente Hermes.

## Estrutura

```
ander-hub/
├─ .claude-plugin/marketplace.json   # índice do marketplace (Claude Code/Cowork)
├─ plugins/
│  └─ <id>/
│     ├─ .claude-plugin/plugin.json
│     └─ skills/<id>/SKILL.md
├─ pets/
│  └─ juca/ (pet.json + spritesheet.webp)
└─ README.md
```

## Adicionar um item novo

1. Dropar a pasta em `plugins/<id>/skills/<id>/` (skill) ou `pets/<id>/` (pet).
2. Registrar no `marketplace.json` (se for plugin/skill).
3. Somar uma entrada em `site/app/hub/lib/registry.ts` pra aparecer na vitrine.
