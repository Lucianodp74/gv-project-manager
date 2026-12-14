# Piano di audit — Claude Code

## Obiettivo
Eseguire una revisione completa in sola lettura di GV Project Manager prima di proporre modifiche. Il risultato deve essere un rapporto prioritizzato e riproducibile, non una riscrittura dell'app.

## Fase 0 — Baseline
- Verificare branch, commit e working tree.
- Leggere package.json, README, configurazione Next.js e struttura completa di app/, components/, lib/ e sql/.
- Identificare tutte le route API, le query Supabase, le viste, le funzioni SQL, le policy RLS e le variabili d'ambiente (solo nomi, mai valori).
- Verificare build e test disponibili senza modificare dati o configurazioni.

## Fase 1 — Sicurezza
- Inventariare ogni endpoint GET/POST/PATCH/PUT/DELETE.
- Per ogni endpoint verificare identità chiamante, autorizzazione, appartenenza del record al progetto corretto, validazione payload e gestione errori.
- Mappare tabelle esposte e policy RLS: anon, authenticated e ruoli applicativi.
- Cercare credenziali hard-coded, fallback a chiavi, segreti in client bundle/log e configurazioni OAuth.
- Non cambiare policy o chiavi durante l'audit.

## Fase 2 — Integrità e coerenza dati
- Mappare relazioni progetto-pratica-attività-scadenza-documento-professionista-SPV.
- Individuare scritture multiple non atomiche, duplicati, cancellazioni a cascata, aggiornamenti concorrenti e campi derivati.
- Confrontare gli stati usati nei componenti, nelle API, nelle viste e nel database.
- Verificare che il completamento/riapertura delle attività mantenga coerenti date e stato.
- Verificare che le fasi Terna e le conferme sequenziali non possano essere saltate.
- Verificare coerenza dei dati tra Control Tower, scheda progetto, attività e connessioni.

## Fase 3 — Affidabilità e performance
- Individuare query con limiti fissi, assenza di paginazione, N+1, caricamenti duplicati e cache incoerenti.
- Verificare fallback che trasformano errori in array vuoti o valori apparentemente validi.
- Verificare gestione loading, error, retry, timeout e feedback di salvataggio.
- Controllare rendering mobile e accessibilità dei flussi principali.

## Fase 4 — Test e qualità
- Inventariare i test esistenti.
- Proporre test unitari per funzioni di stato e date.
- Proporre test API con Supabase mockato o ambiente di test separato.
- Proporre test end-to-end per: modifica progetto, creazione/modifica/completamento attività, pratica connessione, conferma Terna, professionisti, collegamento/rimozione documento.
- Non usare il database di produzione per test.

## Output richiesto
Creare un rapporto `docs/CLAUDE_CODE_AUDIT_REPORT.md` contenente:
1. Sintesi esecutiva.
2. Architettura e mappa dei moduli.
3. Tabella delle criticità con gravità, percorso/linee, evidenza, impatto e rimedio.
4. Rischi di sicurezza separati dai problemi funzionali.
5. Incongruenze tra interfaccia/API/database.
6. Test mancanti e piano di copertura.
7. Piano di intervento ordinato per rischio e dipendenze.
8. Per ogni intervento: file coinvolti, rischio regressione, test e rollback.

## Vincoli
- Modalità sola lettura: non modificare codice, schema, policy, dati, configurazioni o dipendenze.
- Non creare record di test su Supabase reale.
- Non eseguire deploy o merge.
- Non stampare o includere segreti nel rapporto.
- Distinguere fatti verificati, ipotesi e raccomandazioni.
- Fermarsi e chiedere approvazione se l'audit richiede accesso a dati reali o operazioni non reversibili.
