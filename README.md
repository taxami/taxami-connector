# TaxAmi Connector

Pacchetto per usare gli strumenti fiscali di TaxAmi dentro gli assistenti AI che uno studio ha già: Claude Code / Cowork, Antigravity e Codex CLI. Non è un servizio nuovo: collega l'assistente al server MCP pubblico di TaxAmi (`https://mcp.taxami.it/mcp`) e aggiunge una skill di metodo per usarlo bene.

Pagina pubblica: https://taxami.it/mcp. Privacy: https://taxami.it/privacy. Assistenza e segnalazioni di sicurezza: info@taxami.it. Licenza: MIT (vedi `LICENSE`).

**In English**: read-only Italian tax research (statutes in force, official guidance, tax case law) and deterministic tax calculators from TaxAmi, plus a method skill that makes the assistant cite its sources. The plugin contains no scripts, hooks or local servers: it connects only to `https://mcp.taxami.it/mcp`, with no login. See "Dati e privacy" for what is sent and where.

## Esempi

- «Leggimi l'articolo 15 del TUIR vigente e indicami fonte e data di aggiornamento.»
- «Quanto paga di imposta sostitutiva e contributi INPS un forfettario con 30.000 euro di ricavi nei servizi, in Gestione Separata?»
- «Entro quando va proposto il ricorso tributario per un atto notificato il 10 luglio 2026, senza altre sospensioni?»

## Che cosa fa

- Cerca nella normativa vigente, nella prassi amministrativa e nella giurisprudenza tributaria.
- Legge il testo integrale di un articolo di legge.
- Esegue calcoli deterministici: termini del processo tributario, sanzioni, acconti, regime forfettario, indici di crisi, scadenzario.
- La skill `metodo-quesito-fiscale` guida l'assistente: norma sempre cercata e mai citata a memoria, prassi e giurisprudenza con l'esito dichiarato anche quando è vuoto, calcolatori al posto del calcolo a mano, risposta con fonte / deduzione / valutazione separate, data di riferimento, conclusione e verifiche che la ribalterebbero.

## Che cosa NON fa

- **Sola lettura**: tutti gli strumenti sono dichiarati in sola lettura. Non scrivono nulla, né da TaxAmi né sul computer dello studio.
- **Nessun accesso ai tuoi file**: il pacchetto non legge file né conversazioni, non apre pratiche e non accede a un account. TaxAmi riceve solo il testo che l'assistente passa allo strumento.
- **Nessun adempimento**: non presenta dichiarazioni, non invia comunicazioni, non versa, non genera F24.
- **Non sostituisce il professionista**: le risposte sono generate da un assistente automatico e possono contenere errori. Non è consulenza fiscale: prima di usarle per un caso concreto vanno verificate da un professionista.

## Dati e privacy

- **Che cosa riceve TaxAmi**: la frase di ricerca o i parametri del calcolo. Conviene non scrivere nomi o codici fiscali: serve il tema, non la persona.
- **Dove passa**: per `cerca_norme`, `cerca_prassi` e `cerca_giurisprudenza` il testo della ricerca viene inviato, tramite OpenRouter (USA), a Microsoft Azure, che calcola il vettore di ricerca. Gli altri strumenti non inviano dati a terzi per la risposta.
- **Che cosa non viene salvato**: il testo delle ricerche e i parametri dei calcoli non finiscono nei log di TaxAmi.
- **Che cosa viene salvato**: per il limite giornaliero, un'impronta cifrata dell'indirizzo IP, per al massimo 24 ore, su Upstash (Unione europea). Per le statistiche, a ogni chiamata: nome dello strumento, esito, durata e tipo di assistente (per esempio `claude` o `codex`), senza indirizzo IP né identificativi della persona.
- Informativa completa: https://taxami.it/privacy.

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

Nell'app Claude per computer:

1. Aprire **Plugin**, premere **Aggiungi** → **Aggiungi marketplace** e scrivere `taxami/taxami-connector` (app in inglese: **Customize** → **Plugins** → **Add marketplace**).
2. Installare il plugin TaxAmi.
3. Se il connettore non risulta collegato, aprire il plugin e collegare il server TaxAmi.

Per richiamare la skill a mano: `/metodo-quesito-fiscale`.

### Antigravity

La radice del pacchetto include il manifest nativo Antigravity (`plugin.json`, `mcp_config.json`, `assets/logo.png`) e condivide la stessa skill `skills/metodo-quesito-fiscale/SKILL.md`.

Per installarlo globalmente per l'utente, clonare o copiare questa cartella in:

- macOS / Linux: `~/.gemini/config/plugins/taxami/`
- Windows: `%USERPROFILE%\.gemini\config\plugins\taxami\`

In alternativa, per attivarlo solo su un progetto, copiarlo in `.agents/plugins/taxami/`. Antigravity scopre automaticamente il plugin (`TaxAmi - Fisco italiano`), espone il server MCP `taxami_mcp` con i 10 strumenti in sola lettura e carica la skill `metodo-quesito-fiscale`.

### Codex CLI

Installazione del pacchetto completo, strumenti e skill:

```bash
codex plugin marketplace add taxami/taxami-connector
codex plugin add taxami-connector@taxami
```

Solo il server, senza la skill: aggiungere in `~/.codex/config.toml` il blocco di `codex/config.toml.example`:

```toml
[mcp_servers.taxami]
url = "https://mcp.taxami.it/mcp"
```

## Limiti d'uso

Il server è gratuito e senza login, con limiti per indirizzo IP che possono cambiare:

- chiamate agli strumenti: 100 al giorno per IP; per gli IP dei connettori di Claude 2.000 al giorno;
- raffica: 120 richieste al minuto per IP, tutte le richieste comprese;
- una chiamata ha al massimo 45 secondi, oltre i quali l'assistente riceve un errore;
- richieste oltre 256 KB e batch JSON-RPC sono rifiutati.

## Se qualcosa non funziona

- **Gli strumenti non compaiono**: controllare che il connettore TaxAmi del plugin sia collegato, poi aprire una nuova conversazione.
- **«Troppe richieste» o limite giornaliero raggiunto**: attendere; il limite giornaliero si azzera entro 24 ore.
- **Risposta lenta o errore temporaneo**: ripetere la richiesta con una ricerca più breve.
- **Una norma, una circolare o una sentenza non si trova**: la banca dati non contiene tutto; verificare sulla fonte ufficiale.
- **Altro problema, o un errore in una risposta**: scrivere a info@taxami.it con la domanda fatta, senza dati di clienti.
