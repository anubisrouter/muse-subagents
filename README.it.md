# Muse Sub-Agents

**Sub-agenti economici per Muse Code.** Affida test, revisioni e lavoro ripetitivo a sub-agenti che costano fino al 70% in meno rispetto a farlo in Muse, oppure US$ 0 con i modelli gratuiti.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [עברית](README.he.md) · [Русский](README.ru.md) · **Italiano**

```
https://api.anubisrouter.com/mcp
```

Muse resta al comando: pianifica, decide e integra. I sub-agenti fanno il lavoro ripetitivo, fino a 10 alla volta. Girano su [Anubis Router](https://anubisrouter.com/it) e si collegano a Muse via MCP. Non c'è niente da installare: questo repository è solo una guida.

---

## Perché i sub-agenti

- **Costano meno.** Un sub-agente con Claude Sonnet 5.5 costa US$ 0,0225 a chiamata; al prezzo ufficiale, US$ 0,075.
- **In parallelo.** Una richiesta di Muse diventa fino a 10 attività contemporanee.
- **I limiti di Muse durano di più.** Il modello principale fa solo il lavoro che ha bisogno di lui.
- **Un secondo cervello.** Un altro modello rivede il codice di Muse o dà un secondo parere quando si blocca.
- **Gratis quando vuoi.** 45 modelli costano US$ 0 a chiamata.

---

## Inizia subito

1. Crea un account gratuito su [anubisrouter.com/it/signup](https://anubisrouter.com/it/signup) e copia la tua chiave API (`anubis_...`).
2. Incolla il blocco qui sotto in Muse Code.
3. Incolla la chiave quando Muse la chiede.

### Incolla questo in Muse

```text
Configura i sub-agenti di Anubis in questo progetto via MCP.

- URL: https://api.anubisrouter.com/mcp
- Trasporto: streamable HTTP
- Header: Authorization: Bearer <la mia chiave API di Anubis>  (chiedimi la chiave, non inventarla)
- Aggiungilo in ~/.config/muse/settings.json, dentro "mcp_servers", con il nome "anubis" e mode "optional".

Dopo il collegamento, chiama list_models e get_balance per confermare che funziona.

Da ora in poi lavora come capo e usa i sub-agenti:
- Affida il lavoro autonomo (test, codice ripetitivo, documentazione, traduzioni, piccoli refactoring)
  con delegate_task, oppure delegate_batch per un massimo di 10 attività indipendenti in parallelo.
  Invia tutto il codice e il contesto che servono al sub-agente: vede solo quello che gli mandi.
- Livello "fast" per le attività semplici, "standard" di default, "max" solo per i problemi più difficili.
- Esegui review_code sui miei diff prima del commit. Usa ask_model quando restiamo bloccati su un bug.
- Per il lavoro a basso rischio usa sub-agenti gratuiti (list_models con "free").
- Rivedi ogni risultato di un sub-agente prima di applicarlo. Mostra la spesa con get_usage quando te lo chiedo.
```

### Oppure configuralo a mano

```json
// ~/.config/muse/settings.json
{
  "mcp_servers": {
    "anubis": {
      "transport": "streamable_http",
      "url": "https://api.anubisrouter.com/mcp",
      "headers": { "Authorization": "Bearer ${ANUBIS_API_KEY}" },
      "mode": "optional"
    }
  }
}
```

Lo stesso server funziona anche in Claude Code, Cursor e in qualsiasi altro client MCP.

---

## Cosa fanno i tuoi sub-agenti

| Strumento | Cosa fa il sub-agente |
|---|---|
| `delegate_task` | Prende un'attività autonoma e restituisce il risultato. Accetta immagini. |
| `delegate_batch` | Fino a 10 sub-agenti su attività indipendenti (4 in parallelo). |
| `review_code` | Rivede un diff ed elenca i problemi, dal più grave al meno grave. Accetta screenshot. |
| `ask_model` | Dà un secondo parere su un bug o una scelta di design. Accetta immagini. |
| `compare_models` | Da 2 a 4 modelli rispondono alla stessa domanda, affiancati. |
| `list_models` | Elenca i livelli e tutti i modelli che la tua chiave può usare, con i prezzi. |
| `get_usage` | Mostra quanto hanno speso i sub-agenti oggi e negli ultimi 7 giorni. |
| `get_balance` | Mostra il credito residuo. |

`delegate_task` e `ask_model` restituiscono un `thread_id`, così Muse può continuare a parlare con lo stesso sub-agente fino a 1 ora.

---

## Scegli il sub-agente

| Livello | Modello di default | A chiamata | Ufficiale | Risparmio |
|---|---|---|---|---|
| `fast` | DeepSeek V4 Flash | US$ 0,00058 | US$ 0,001 | 42% |
| `standard` | Claude Sonnet 5.5 | US$ 0,0225 | US$ 0,075 | 70% |
| `max` | Claude Opus 5.5 | US$ 0,045 | US$ 0,15 | 70% |

Al posto di un livello, Muse può passare l'ID di qualsiasi modello di un catalogo di oltre 160. Se il modello di default di un livello non risponde, Anubis passa da solo al successivo. Le chiamate fallite non vengono addebitate.

### Quanto costa in pratica

| Lavoro | Livello | Circa |
|---|---|---|
| Test unitari per 10 file con `delegate_batch` | `fast` | meno di 1 centesimo di dollaro |
| Revisione di una pull request prima del commit | `standard` | 2 centesimi di dollaro |
| Secondo parere del modello più forte su un bug difficile | `max` | 5 centesimi di dollaro |
| Una giornata intera di lavoro delegato | misto | US$ 0,50 |

---

## Sub-agenti gratuiti (US$ 0)

45 modelli costano **US$ 0 a chiamata**. Vanno bene per bozze, documentazione, test semplici, traduzioni e riassunti. Muse li trova con `list_models` e `"free"`, oppure ne indichi uno tu:

| ID del modello | Adatto a |
|---|---|
| `qwen/qwen3-coder-plus` | Scrivere e rifattorizzare codice |
| `qwen/qwen3.8-max-preview` | Ragionamento generale |
| `qwen/qwen3.6-plus` | Attività quotidiane |
| `nvidia/nemotron-3-ultra-550b-a55b` | Ragionamento lungo e difficile |
| `nvidia/nemotron-3.5-super-vl` | Attività con immagini |
| `google/gemma-4-31b-it` | Risposte generali rapide |
| `cohere/north-mini-code` | Piccole attività di codice |
| `cohere/command-a-reasoning` | Analisi e pianificazione |

```text
Usa delegate_batch con il modello "qwen/qwen3-coder-plus" per documentare questi 6 file.
```

I modelli gratuiti non costano nulla, ma l'account deve avere un saldo positivo per fare chiamate; una piccola ricarica dura a lungo. L'elenco aggiornato è su [anubisrouter.com/it/models](https://anubisrouter.com/it/models).

---

## Sub-agenti senza rifiuti

Per ricerca sulla sicurezza, red teaming e altri lavori in cui i modelli comuni si rifiutano, usa un modello abliterated, a cui sono stati rimossi i rifiuti. Consigliato: `deepseek/deepseek-v4.1-flash-1017-abliterated`, a US$ 0,20 / US$ 0,80 per 1M di token (ufficiale: US$ 0,30 / US$ 1,20). Passalo come `model` a qualsiasi strumento.

---

## La spesa sotto controllo

- **Credito prepagato.** Nessun abbonamento. Spendi solo quello che ricarichi.
- **Limite di spesa per chiave.** Crea una chiave solo per Muse e dalle un tetto.
- **Avviso di saldo basso.** Gli strumenti avvisano Muse quando il credito sta finendo.
- **`get_usage`.** Vedi la spesa per strumento e per livello in qualsiasi momento.
- **Le chiamate fallite sono gratis.**

---

## Richieste da provare

```text
Dividi la migrazione di questi 8 componenti in attività indipendenti e affidale ai
sub-agenti con delegate_batch al livello "fast". Poi rivedi e integra.
```

```text
Prima del commit, fai eseguire a un sub-agente review_code sul diff attuale, con focus su "sicurezza".
```

```text
Siamo bloccati su questa race condition. Chiedi un secondo parere al livello "max"
con ask_model e confrontalo con la tua opinione.
```

```text
Usa compare_models per chiedere a 3 modelli quale di questi due schemi di database scala meglio.
```

```text
Quanto sono costati oggi i sub-agenti? Usa get_usage e get_balance.
```

---

## Domande frequenti

**Sostituisce Muse?**
No. Muse è il capo. I sub-agenti sono mani più economiche per il lavoro che non ha bisogno del modello principale.

**I sub-agenti vedono il mio repository?**
No. Vedono solo quello che Muse invia in ogni chiamata.

**Con quali client funziona?**
Con qualsiasi client MCP che supporti streamable HTTP: Muse Code, Claude Code, Cursor, Windsurf, VS Code e altri.

**C'è un file per gli agenti?**
Sì. [AGENTS.md](AGENTS.md) contiene le istruzioni scritte per Muse stesso. Mandagli il link e saprà cosa fare.

---

## Link

[Pagina di Muse](https://anubisrouter.com/it/muse) · [Crea un account](https://anubisrouter.com/it/signup) · [Modelli e prezzi](https://anubisrouter.com/it/models) · [Articoli](https://anubisrouter.com/it/articles) · [X @anubisrouter](https://x.com/anubisrouter)

---

<sub>Muse e Muse Code sono marchi di Meta Platforms, Inc. Anubis Router è un servizio indipendente, non affiliato né approvato da Meta. I prezzi sono stati verificati a dicembre 2026 e possono cambiare. I prezzi aggiornati sono su anubisrouter.com/it/models.</sub>
