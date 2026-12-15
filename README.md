# TaxAmi Connector

Pacchetto per usare gli strumenti fiscali di TaxAmi dentro gli assistenti AI che uno studio ha già: Claude Code / Cowork, Antigravity e Codex CLI. Non è un servizio nuovo: collega l'assistente al server MCP pubblico di TaxAmi (`https://mcp.taxami.it/mcp`) e aggiunge una skill di metodo per usarlo bene.

Pagina pubblica: https://taxami.it/mcp. Privacy: https://taxami.it/privacy. Licenza: MIT (vedi `LICENSE`).

## Che cosa fa

- Cerca nella normativa vigente, nella prassi amministrativa e nella giurisprudenza tributaria.
- Legge il testo integrale di un articolo di legge.
- Esegue calcoli deterministici: termini del processo tributario, sanzioni, acconti, regime forfettario, indici di crisi, scadenzario.
- La skill `metodo-quesito-fiscale` guida l'assistente: norma sempre cercata e mai citata a memoria, prassi e giurisprudenza con l'esito dichiarato anche quando è vuoto, calcolatori al posto del calcolo a mano, risposta con fonte / deduzione / valutazione separate, data di riferimento, conclusione e verifiche che la ribalterebbero.

## Che cosa NON fa

- **Sola lettura**: tutti gli strumenti sono dichiarati in sola lettura. Non scrivono nulla, né da TaxAmi né sul computer dello studio.
- **Nessun dato del cliente a TaxAmi** oltre al testo che l'assistente passa allo strumento (la frase di ricerca o i parametri del calcolo). Il pacchetto non legge file, non apre pratiche, non accede a un account. Conviene non scrivere nelle ricerche nomi o codici fiscali: serve il tema, non la persona.
- **Nessun adempimento**: non presenta dichiarazioni, non invia comunicazioni, non versa, non genera F24.
- **Non sostituisce il professionista**: il server dichiara all'avvio di essere un assistente automatico basato su intelligenza artificiale, le cui risposte possono contenere errori.

## Strumenti

Elenco degli strumenti esposti dal server, tenuto allineato al server da un controllo automatico.

<!-- STRUMENTI:INIZIO -->
| Strumento | Che cosa fa | Parametri |
| --- | --- | --- |
| `cerca_norme` | Ricerca semantica negli articoli di legge vigenti (Normattiva), nei principi ISA Italia, nei provvedimenti dell'Agenzia delle Entrate e nelle schede di TaxAmi; riconosce anche i riferimenti espliciti (es. «art. 2 DPR 633/1972») | `query`, `includi_non_vigenti`, `limite` |
| `leggi_articolo` | Testo integrale vigente di un articolo, con rubrica, vigenza e data di aggiornamento; con `comma` solo quel comma | `atto`, `articolo`, `comma` |
| `cerca_prassi` | Circolari, risoluzioni, interpelli e provvedimenti di Agenzia Entrate, Dogane, Dipartimento Finanze, MEF e circolari/messaggi INPS | `query`, `tipo`, `ente`, `anno_min`, `limite` |
| `cerca_giurisprudenza` | Pronunce delle Corti di Giustizia Tributaria e della Cassazione in materia tributaria | `query`, `materia`, `anno_min`, `limite` |
| `calcola_forfettario` | Imponibile, contributi e imposta sostitutiva del regime forfettario, con soglia di ricavi | `ricavi`, `categoria`, `startup`, `gestione`, `aliquota_cassa`, `riduzione_35`, `iscritto_ante_1996` |
| `calcola_acconti` | Acconti IRPEF/IRES/IRAP (metodo storico o previsionale), scadenze 2024-2027 e proroghe | `imposta_anno_precedente`, `riparto`, `anno`, `soggetto`, `proroga_isa_forfettari`, `differimento_30_giorni`, `metodo`, `imposta_prevista` |
| `calcola_sanzione_omesso_versamento` | Sanzione per omesso o tardivo versamento, riduzioni, ravvedimento operoso e interessi | `importo_non_versato`, `data_scadenza_versamento`, `data_versamento_tardivo`, `esito_controllo`, `data_elaborazione_comunicazione`, `ricezione`, `data_ricezione`, `data_trasmissione_intermediario`, `interessi`, `ravvedimento`, `termine_dichiarazione` |
| `calcola_termine_processuale` | Scadenza del ricorso (60 giorni) o della costituzione in giudizio (30 giorni) con sospensione feriale | `tipo`, `data_evento`, `altre_sospensioni` |
| `calcola_indici_crisi` | Segnali dell'art. 3 c. 4 CCII, patrimonio netto, DSCR e indici settoriali CNDCEC (riferimento non vincolante) | `settore`, `ricavi`, `patrimonioNetto`, `debitiTotali`, `attivoTotale`, `attivitaBreve`, `passivitaBreve`, `oneriFinanziari`, `cashFlowOperativo`, `debitiPrevidenzialiTributari`, `dscr`, `retribuzioniScaduteOltre30gg`, `monteSalariMensile`, `debitiFornitoriScaduti90gg`, `debitiFornitoriNonScaduti`, `esposizioniBancarieScadute60gg`, `totaleEsposizioniBancarie`, `segnalazioneCreditoriPubblici` |
| `scadenze_fiscali` | Scadenzario per regime (forfettario o ordinario) in un periodo, con slittamento al primo giorno lavorativo | `regime`, `dal`, `giorni`, `includi_altri_soggetti` |
<!-- STRUMENTI:FINE -->

## Installazione

Endpoint: `https://mcp.taxami.it/mcp`, trasporto HTTP streamable, nessun login e nessuna chiave.

### Claude Code

Installazione dal repository pubblico:

```
/plugin marketplace add taxami/taxami-connector
/plugin install taxami-connector@taxami
```

In un passo solo:

```
/plugin install taxami-connector --marketplace taxami/taxami-connector
```

Per provarlo da una copia locale senza installarlo:

```bash
claude --plugin-dir ./taxami-connector
```

Solo il server, senza la skill, in un comando:

```bash
claude mcp add --transport http taxami https://mcp.taxami.it/mcp
```

Con il plugin la skill si chiama `/taxami-connector:metodo-quesito-fiscale` e viene caricata da Claude quando il quesito è fiscale.

### Cowork

Cowork legge i plugin con la stessa struttura. **Da verificare**: il percorso di caricamento di un plugin locale in Cowork (carica la cartella o una marketplace) non è stato verificato in questa ricognizione.

### Antigravity

La radice del pacchetto include il manifest nativo Antigravity (`plugin.json`, `mcp_config.json`, `assets/logo.png`) e condivide la stessa skill `skills/metodo-quesito-fiscale/SKILL.md`.

Per installarlo globalmente per l'utente, clonare o copiare questa cartella in:

- macOS / Linux: `~/.gemini/config/plugins/taxami/`
- Windows: `%USERPROFILE%\.gemini\config\plugins\taxami\`

In alternativa, per attivarlo solo su un progetto, copiarlo in `.agents/plugins/taxami/`. Antigravity scopre automaticamente il plugin (`TaxAmi - Fisco italiano`), espone il server MCP `taxami_mcp` con i 10 strumenti in sola lettura e carica la skill `metodo-quesito-fiscale`. Verificato su Antigravity Windows il 15/12/2026.

### Codex CLI

Aggiungere in `~/.codex/config.toml` il blocco di `codex/config.toml.example`:

```toml
[mcp_servers.taxami]
url = "https://mcp.taxami.it/mcp"
```

**Da verificare**: formato letto sulla documentazione ufficiale di Codex, non provato su una installazione reale. Codex non legge le skill di Claude: per il metodo, copiare i punti di `skills/metodo-quesito-fiscale/SKILL.md` nelle istruzioni del progetto (`AGENTS.md`).

## Limiti d'uso

Fase 1 del server, senza login, con limiti per indirizzo IP (valori di codice e di default; l'amministrazione del server può cambiarli):

- chiamate agli strumenti: 100 al giorno per IP; per gli IP dei connettori di Claude 2.000 al giorno;
- raffica: 120 richieste al minuto per IP, tutte le richieste comprese;
- una chiamata ha al massimo 45 secondi, oltre i quali l'assistente riceve un errore;
- richieste oltre 256 KB e batch JSON-RPC sono rifiutati.

Se il server è spento l'endpoint risponde 404 e il connettore non funziona. Verifica il 09/12/2026: l'endpoint rispondeva a `initialize` e `tools/list`.
