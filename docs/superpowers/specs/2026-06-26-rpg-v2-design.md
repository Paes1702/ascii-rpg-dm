# ASCII RPG Dungeon Master — v2 Design Spec

**Data:** 2026-06-26
**Arquivo alvo:** `index.html` (single-file, sem build step)

---

## Objetivo

Expandir o jogo com criação de personagem mais profunda (raças, classes, backstories, skills), melhorar o comportamento do DM (inventário, divagação, animações de dado, cores por speaker), e melhorar a UI (overlay de ficha, tooltips, ASCII art mais elaborada).

---

## 1. Arquitetura — Nova Seção `GAME DATA`

O script ganha uma seção `=== GAME DATA ===` inserida entre `STATE` e `RPG ENGINE`. Contém apenas dados estáticos — sem lógica. Todos os engines referenciam essa seção.

**Ordem das seções no script:**
```
CONFIG → STATE → GAME DATA → ASCII ART → RPG ENGINE →
AUDIO ENGINE → DICE SYSTEM → UI ENGINE → AI ENGINE →
SAVE SYSTEM → GAME LOOP → EVENT LISTENERS
```

### 1.1 Estrutura de GAME DATA

```javascript
// RACES[id] = { name, bonuses:{str,dex,con,int,wis,cha}, ability:{name,desc,type,uses} }
// CLASSES[id] = { name, hpDie, bonuses:{...}, passive:{name,desc}, active:{name,desc,uses} }
// BACKSTORIES[id] = { name, skillBonuses:{skill:pts}, attrBonuses:{attr:delta},
//                     passive:{name,desc}, hook }
// SKILLS = ['furtividade','atletismo','persuasao','intimidacao','enganacao',
//           'investigacao','arcanismo','sobrevivencia','medicina',
//           'rastreamento','ferramentas','religiao']
```

---

## 2. Raças (9 total)

Base neutra de todos os atributos: **8**. Os deltas de raça, classe e backstory são somados sobre essa base antes dos 5 pontos livres.

### Raças originais

| Raça | FOR | DES | CON | INT | SAB | CAR | Ability |
|------|-----|-----|-----|-----|-----|-----|---------|
| **Humano** | +1 | +1 | +1 | +1 | +1 | +1 | *Versatilidade* — 1 ponto extra de skill na criação; 1×/sessão improvisa qualquer ação com vantagem |
| **Elfo** | 0 | +3 | −1 | +2 | +1 | +1 | *Sentidos Élfico* — imune a sono mágico; vantagem em percepção e detecção de segredos |
| **Anão** | +2 | 0 | +3 | 0 | +1 | −1 | *Teimosia Anã* — vantagem em saves contra veneno/petrificação; 1×/sessão evita morte chegando a 1 HP (save CON) |
| **Halfling** | 0 | +2 | +1 | 0 | +1 | +2 | *Sortudo* — 1×/sessão re-rola qualquer dado que caiu em 1 (mantém o segundo resultado) |

### Raças novas

| Raça | FOR | DES | CON | INT | SAB | CAR | Ability |
|------|-----|-----|-----|-----|-----|-----|---------|
| **Orc** | +4 | +1 | +3 | −2 | 0 | −1 | *Grito de Guerra* — +2 FOR e +1 dano por 3 turnos; 1×/combate |
| **Gnomo** | −1 | +2 | 0 | +4 | +1 | 0 | *Ilusionista Nato* — cria ilusão que faz inimigo perder próximo ataque (save magia); 1×/combate |
| **Meio-Elfo** | 0 | +2 | 0 | +1 | 0 | +3 | *Charme Natural* — vantagem em persuasão com NPCs; pode tentar negociar onde outros não podem |
| **Tiefling** | 0 | +1 | 0 | +2 | 0 | +3 | *Herança Infernal* — resistência a fogo; 1×/descanso lança Chamas Infernais (1d6 fogo, à distância) |
| **Draconato** | +3 | −1 | +2 | 0 | 0 | +2 | *Sopro Dragônico* — elemento escolhido na criação (fogo/gelo/relâmpago); 2d6 em cone; 1×/combate |

---

## 3. Classes (9 total)

### Deltas de atributo por classe (somados sobre a base + raça)

| Classe | HP | FOR | DES | CON | INT | SAB | CAR |
|--------|-----|-----|-----|-----|-----|-----|-----|
| **Guerreiro** | d8 | +4 | +1 | +3 | 0 | 0 | +1 |
| **Mago** | d4 | −2 | 0 | −1 | +5 | +2 | +1 |
| **Clérigo** | d6 | +1 | 0 | +2 | 0 | +4 | +2 |
| **Ladino** | d6 | 0 | +5 | 0 | +1 | −1 | +2 |
| **Bárbaro** | d12 | +5 | +1 | +4 | −2 | −1 | 0 |
| **Paladino** | d10 | +3 | 0 | +2 | 0 | +1 | +3 |
| **Ranger** | d8 | +1 | +4 | +1 | 0 | +3 | 0 |
| **Druida** | d8 | −1 | +1 | +2 | +1 | +5 | 0 |
| **Bardo** | d8 | −1 | +3 | 0 | +1 | 0 | +5 |

### Habilidades por classe

| Classe | Passiva | Ativa (1×/combate salvo indicado) |
|--------|---------|----------------------------------|
| **Guerreiro** | *Ataque Extra* — nível 3+, ataca 2×/turno | *Segundo Fôlego* — recupera 1d6+nível HP |
| **Mago** | *Grimório Expandido* — 1 feitiço extra por nível | *Toque Arcano* — 1d4 dano arcano melee (1×/descanso) |
| **Clérigo** | *Graça Divina* — +2 em saves contra magia | *Canal Divino* — expulsa mortos-vivos OU cura 1d8+SAB (1×/descanso) |
| **Ladino** | *Evasão* — área: sucesso=0 dano, falha=metade | *Ataque Furtivo* — +1d6 dano quando tem vantagem |
| **Bárbaro** | *Instinto Bruto* — age primeiro ao entrar em Fúria | *Fúria* — +2 ataques, resistência física, 3 turnos |
| **Paladino** | *Aura de Proteção* — aliados próximos +2 em saves | *Golpe Sagrado* — +2d6 dano divino num ataque |
| **Ranger** | *Inimigo Favorito* — +2 ataque/dano vs tipo escolhido | *Tiro Certeiro* — ignora cobertura e penalidades de distância |
| **Druida** | *Sentidos da Natureza* — detecta armadilhas/criaturas ocultas | *Forma Selvagem* — transforma em animal por 3 turnos |
| **Bardo** | *Coringa* — +1 em todas as skills | *Inspiração Bárdica* — +1d6 em rolagem de aliado |

---

## 4. Backstories (10 total)

Cada backstory adiciona deltas de atributo, bônus de skill e uma habilidade passiva.

| Backstory | Delta atributos | Bônus de skill | Passiva | Gancho |
|-----------|-----------------|----------------|---------|--------|
| **Soldado** | FOR +1, DES +1 | +2 Intimidação, +2 Atletismo | +1 ataque quando aliados adjacentes | "Cicatrizes de uma guerra que nunca acabou para você" |
| **Eremita** | SAB +2, CON +1 | +2 Sobrevivência, +2 Medicina | Regenera +1 HP extra por descanso longo | "Você aprendeu segredos que não deveriam ser conhecidos" |
| **Nobre** | CAR +2, INT +1 | +2 Persuasão, +2 Religião | Desconto 10% em comércios; acesso a nobres | "Seu título atrai tanto aliados quanto assassinos" |
| **Criminoso** | DES +1, CAR +1 | +2 Furtividade, +2 Enganação | Conhece contatos do submundo em cada cidade | "Uma dívida com a Guilda ainda não foi paga" |
| **Sábio** | INT +2, SAB +1 | +2 Arcanismo, +2 Investigação | Identifica magias e itens automaticamente | "Uma descoberta proibida destruiu tudo que você amava" |
| **Caçador** | DES +2, SAB +1 | +2 Rastreamento, +2 Sobrevivência | Vantagem em emboscadas em terreno natural | "Você rastreia algo há anos — e agora ele te rastreia" |
| **Órfão das Ruas** | DES +1, CON +1 | +2 Furtividade, +2 Atletismo | Sobrevive com metade dos suprimentos normais | "Confiar nas pessoas é um luxo que você nunca teve" |
| **Artesão** | INT +1, CON +1 | +2 Ferramentas, +2 Investigação | Repara equipamentos quebrados em descanso | "Sua obra-prima foi roubada — você sabe por quem" |
| **Marinheiro** | CON +2, DES +1 | +2 Atletismo, +2 Sobrevivência | Vantagem em ambientes aquáticos/navais | "Você perdeu seu navio e sua tripulação numa tempestade" |
| **Acolito** | SAB +2, CAR +1 | +2 Religião, +2 Persuasão | +2 em saves contra magia das trevas | "Sua fé foi abalada por algo que não deveria ter visto" |

---

## 5. Sistema de Skills

12 skills alocáveis. O jogador recebe na criação:
- **5 pontos base**
- **bônus da backstory** (varia, +2/+2 tipicamente)
- **Humano** ganha +1 ponto extra

**Máximo 4 pontos em qualquer skill na criação.** Valor mínimo: 0.

As skills e o que o DM faz com elas:

| Skill | Usado para |
|-------|-----------|
| Furtividade | Mover sem ser detectado, emboscadas |
| Atletismo | Escalar, nadar, saltar, forcejamento |
| Persuasão | Convencer NPCs, negociar, diplomacia |
| Intimidação | Assustar inimigos, arrancar informação |
| Enganação | Mentir, disfarçar, blefar |
| Investigação | Encontrar pistas, examinar cenas |
| Arcanismo | Identificar magia, itens mágicos, criaturas |
| Sobrevivência | Rastrear, orientar-se, acampar, forragear |
| Medicina | Estabilizar aliados, tratar ferimentos |
| Rastreamento | Seguir pistas físicas, pegadas, rastros |
| Ferramentas | Arrombar fechaduras, armar armadilhas, reparar |
| Religião | Conhecer divindades, rituais, mortos-vivos |

O DM recebe os valores de cada skill no system prompt e os usa para determinar sucesso/falha em testes relevantes (ex: Furtividade 3 vs guarda atento → rola d20 + 3).

---

## 6. Criação de Personagem — Fluxo em 4 Etapas

A tela `#screen-create` exibe um wizard com navegação Anterior/Próximo. Os botões de navegação só avançam quando a etapa está completa.

### Etapa 1 — Identidade
Campos: Nome, Raça, Classe, Backstory (4 selects).
Painel direito (atualiza em tempo real ao mudar seleções):
- Arte ASCII da classe selecionada
- Tabela de deltas finais de atributos (raça + classe + backstory somados sobre base 8)
- Habilidade racial e de classe em destaque
- Descrição da backstory + gancho narrativo

### Etapa 2 — Atributos
Exibe os 6 atributos já calculados (base 8 + deltas de raça + classe + backstory).
O jogador distribui **5 pontos livres** com setas +/− por atributo.
- Mínimo: valor atual calculado (não pode reduzir abaixo do calculado)
- Máximo por atributo: 18
- Contador de pontos restantes visível

### Etapa 3 — Skills
Grid das 12 skills com valor atual (0 + bônus da backstory já aplicado).
O jogador distribui os **5 pontos base** (+ extras se Humano).
- Máximo 4 pontos por skill na criação
- Contador de pontos restantes visível
- Cada skill tem tooltip explicando o que faz

### Etapa 4 — Confirmação
Ficha completa em preview. Botão "Embarcar na Aventura".
Ao clicar:
1. `createCharacter()` é chamado com todos os dados
2. Uma chamada separada ao Gemini gera o **retrato ASCII** (10–14 linhas) baseado em raça+classe+backstory
3. O retrato aparece numa moldura antes da primeira cena

---

## 7. `createCharacter()` atualizado

O objeto personagem ganha os seguintes campos novos:

```javascript
{
  // campos existentes: name, race, cls, level, xp, hp, maxHp, str/dex/con/int/wis/cha, ca, gold, inventory, saveThrows
  backstory: 'soldado',
  skills: { furtividade: 0, atletismo: 3, persuasao: 0, ... },  // valores finais
  racialAbility: { name: 'Grito de Guerra', usesPerCombat: 1, usesLeft: 1 },
  classAbility:  { name: 'Segundo Fôlego',  usesPerCombat: 1, usesLeft: 1 },
  classPassive:  'Ataque Extra',
  portrait: '',   // preenchido após chamada ao Gemini
}
```

`updateCharacterFromState()` passa a aceitar também `skills`, `racialAbilityUses`, `classAbilityUses` no update JSON.

---

## 8. System Prompt — Mudanças

### 8.1 Dados adicionados ao statsJson
```javascript
{
  // existentes...
  backstory: c.backstory,
  skills: c.skills,
  habilidadeRacial: c.racialAbility,
  habilidadeClasse: c.classAbility,
  classePassiva: c.classPassive,
}
```

### 8.2 Novas regras no prompt

```
REGRAS ADICIONAIS:
- Ao final de TODA resposta, inclua:
  ═══ O QUE VOCÊ FAZ? ═══
  seguido de 2-3 opções sugeridas (o jogador pode ignorá-las e agir livremente)

- STATE_UPDATE DEVE incluir o array "inventario" COMPLETO a cada turno que o
  inventário mudar — nunca envie apenas os itens novos, sempre a lista inteira atual

- SEMPRE use <DICE_ROLL>tipo=valor</DICE_ROLL> para TODA rolagem de dado,
  incluindo rolagens dos inimigos. Adicione contexto: <DICE_ROLL>d20=14 Ataque Goblin</DICE_ROLL>

- Use habilidades das skills do jogador: se Furtividade=3, testes de furtividade
  rolam d20+3. Se Atletismo=0, não há bônus.

- Use habilidades raciais e de classe nos momentos oportunos — lembre o jogador
  quando elas podem ser úteis.

TAGS DE SPEAKER (use em toda fala de personagem):
- <NPC:Nome>fala aqui</NPC>     → NPCs aliados ou neutros
- <INIMIGO:Nome>fala aqui</INIMIGO>  → inimigos e antagonistas
- <PLAYER>reação do herói</PLAYER>   → quando descrever reação do jogador

ASCII ART — padrão elevado:
- Mínimo 8 linhas, máximo 16
- Use █ ▓ ▒ ░ para profundidade e volume
- Use ╔ ╗ ╚ ╝ ║ ═ para bordas e estruturas
- Seja criativo e detalhado — prefira arte expressiva a arte simples
```

### 8.3 Chamada de retrato (separada, no início do jogo)

Prompt dedicado enviado antes da aventura começar:
```
Crie uma arte ASCII de 10-14 linhas para este personagem:
Raça: [raça], Classe: [classe], Backstory: [backstory]
Use █ ▓ ▒ ░ para profundidade. Seja criativo e expressivo.
Retorne APENAS a arte, sem texto adicional.
```

---

## 9. Parser de Speakers — `parseGeminiResponse()` atualizado

Novo passo no parser, executado após extrair as outras tags e antes de passar o texto ao typewriter:

```javascript
function applySpeakerColors(text) {
  return text
    .replace(/<NPC:([^>]+)>([\s\S]*?)<\/NPC>/g,
      (_, name, speech) =>
        `<span class="speaker-npc"><span class="speaker-label">[ ${escapeHtml(name)} ]</span> ${escapeHtml(speech)}</span>`)
    .replace(/<INIMIGO:([^>]+)>([\s\S]*?)<\/INIMIGO>/g,
      (_, name, speech) =>
        `<span class="speaker-enemy"><span class="speaker-label">[ ${escapeHtml(name)} ]</span> ${escapeHtml(speech)}</span>`)
    .replace(/<PLAYER>([\s\S]*?)<\/PLAYER>/g,
      (_, speech) =>
        `<span class="speaker-player"><span class="speaker-label">&gt; Você</span> ${escapeHtml(speech)}</span>`);
}
```

CSS a adicionar:
```css
.speaker-npc    { color: var(--text-npc);    display: block; margin: 0.25rem 0; }
.speaker-enemy  { color: var(--text-danger); display: block; margin: 0.25rem 0; }
.speaker-player { color: var(--text-highlight); display: block; margin: 0.25rem 0; }
.speaker-label  { opacity: 0.7; font-size: 11px; }
--text-npc: #4dd9ff;  /* ciano */
```

O texto narrativo passa por dois passos antes de chegar ao typewriter:
1. `escapeHtml(narrativeText)` — escapa todo o texto bruto
2. `applySpeakerColors(escaped)` — substitui tags de speaker por `<span>` coloridos

O typewriter usa `innerHTML +=` (em vez de `textContent +=`) para renderizar os spans. Como o texto já foi escapado no passo 1 antes das substituições do passo 2, não há risco de XSS — o único HTML que chega ao DOM é gerado pelo próprio `applySpeakerColors()`.

---

## 10. UI — Overlay de Ficha (`[I]`)

### HTML
```html
<div id="modal-sheet" style="display:none">
  <!-- ficha completa: HP bar, atributos com tooltip, skills, habilidades, inventário -->
</div>
```

### Comportamento
- Abre: tecla `I` ou botão `[FICHA]` nos quick actions
- Fecha: tecla `I`, `ESC`, ou clique fora
- **Não chama a API** — lê diretamente de `STATE.character`
- Atualiza toda vez que abre (reflete estado atual)

### Tooltips de atributo
Implementados com CSS puro (`::after` + `position: absolute`) em `.attr-tooltip`:

```css
.attr-tooltip { position: relative; cursor: help; }
.attr-tooltip::after {
  content: attr(data-tip);
  position: absolute; bottom: 100%; left: 50%;
  transform: translateX(-50%);
  background: var(--bg-panel); border: 1px solid var(--border);
  color: var(--text-dim); font-size: 11px; padding: 0.3rem 0.5rem;
  white-space: nowrap; pointer-events: none; opacity: 0;
  transition: opacity 0.15s; z-index: 200;
}
.attr-tooltip:hover::after { opacity: 1; }
```

Os mesmos tooltips aparecem na **ficha lateral** do jogo (painel direito) e no **overlay de ficha**.

Textos dos tooltips:
- `data-tip="Dano melee · Peso carregável · Atletismo"` (FOR)
- `data-tip="CA · Iniciativa · Ataques à distância · Furtividade"` (DES)
- `data-tip="HP máximo · Resistência a veneno e doenças"` (CON)
- `data-tip="Feitiços arcanos · Identificar itens · Investigação"` (INT)
- `data-tip="Feitiços divinos · Percepção · Sobrevivência"` (SAB)
- `data-tip="Persuasão · Comércios · Liderança"` (CAR)

---

## 11. Animação de Dado — Contexto

`addDiceLog()` e `animateDiceRoll()` passam a receber um terceiro parâmetro `context` (string livre vinda da tag do DM):

```
<DICE_ROLL>d20=14 Ataque Goblin</DICE_ROLL>
→ animateDiceRoll('d20', '14', 'Ataque Goblin')
→ painel exibe: d20=14 · Ataque Goblin
```

Parser atualizado:
```javascript
const diceRe = /<DICE_ROLL>([a-z0-9]+)=(\d+)([^<]*)<\/DICE_ROLL>/gi;
// grupo 1: tipo, grupo 2: valor, grupo 3: contexto (trim)
```

---

## 12. ASCII Art Estática — Melhorias

As artes de classe e inimigos no `GAME DATA` ganham versões mais detalhadas (12–16 linhas, uso de `█ ▓ ▒ ░`). As artes originais simples são substituídas.

As 9 classes e os inimigos principais (goblin, skeleton, dragon, troll) recebem artes novas. As demais (chest, dungeon_entrance) permanecem.

---

## 13. Bug Fix — Inventário

**Causa:** O DM envia `STATE_UPDATE` com apenas os itens novos, descartando os anteriores.

**Fix (duplo):**
1. System prompt: regra explícita de sempre enviar o array completo (seção 8.2)
2. Código: `updateCharacterFromState()` faz merge em vez de replace quando `update.inventory` é um array com menos itens que o atual — preserva itens existentes e adiciona os novos:

```javascript
if (update.inventory !== undefined) {
  if (Array.isArray(update.inventory) && update.inventory.length > 0) {
    c.inventory = update.inventory; // DM enviou lista completa
  }
  // se vier vazio ou inválido, ignora (não apaga o inventário)
}
```

**Nota:** A estratégia principal é o system prompt. O código é defesa secundária.

---

## 14. Checklist de Entrega

- [ ] Seção `GAME DATA` com 9 raças, 9 classes, 10 backstories, 12 skills
- [ ] Deltas de atributo estáticos para cada raça, classe e backstory
- [ ] Criação em 4 etapas com navegação Anterior/Próximo
- [ ] 5 pontos livres de atributo + sistema de skill points na criação
- [ ] Objeto personagem com `skills`, `racialAbility`, `classAbility`, `backstory`
- [ ] Chamada de retrato ASCII ao iniciar aventura
- [ ] System prompt atualizado (inventário completo, choices, dice tags, speakers, qualidade de arte)
- [ ] Parser de speaker tags (`<NPC:>`, `<INIMIGO:>`, `<PLAYER>`)
- [ ] CSS de cores por speaker (ciano/vermelho/âmbar)
- [ ] `typewriterAppend` aceita HTML (com sanitização)
- [ ] Overlay de ficha (`#modal-sheet`) abre com `I`/`ESC`
- [ ] Tooltips de atributo na ficha lateral E no overlay
- [ ] `animateDiceRoll` aceita contexto, exibe abaixo do resultado
- [ ] Parser de `<DICE_ROLL>` extrai contexto
- [ ] Fix de inventário (merge + system prompt)
- [ ] Arte ASCII melhorada para 9 classes e 4 inimigos principais
- [ ] Botão `[FICHA]` nos quick actions
- [ ] `updateCharacterFromState` aceita `skills`, `racialAbilityUses`, `classAbilityUses`
- [ ] Sem erros no console
