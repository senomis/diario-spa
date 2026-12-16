# Diario SPA: contesto del progetto

Web app per gestire una minipiscina SPA domestica trattata a **bromo**: registro delle misure
dell'acqua (bromo, pH, alcalinità), dei prodotti aggiunti e delle attività periodiche di
manutenzione, con promemoria su Google Calendar. Usata dal proprietario e da alcuni familiari,
quasi sempre da smartphone. **Rispondere all'utente in italiano.**

- Sito: https://senomis.github.io/diario-spa/ (GitHub Pages, branch `main`, cartella root)
- Repository: https://github.com/senomis/diario-spa (pubblico: nessun segreto nel codice)
- Guida utente: `guida.html` (linkata dall'app e dalla pagina di accesso)
- Installazione e amministrazione: `README.md`
- Progetto "fratello" con la stessa impostazione: Canti per la messa
  (`/home/simone/dev/canti-per-la-messa`, repo `senomis/canti-per-la-messa`). I due progetti
  hanno **repository e progetti Supabase separati**: non mescolarli.

## Architettura

- **Sito statico senza build**: HTML + JavaScript (moduli ES) + CSS, nessun framework.
  Libreria da CDN jsDelivr: `@supabase/supabase-js@2.45.4`. Font Manrope da Google Fonts.
- **Supabase** (piano gratuito, progetto dedicato `dgnjlfptztoygrnnzwoq`): Postgres con RLS e
  Auth con **email + password**, registrazione libera **disattivata**, utenti creati dalla
  dashboard. URL e chiave pubblica (publishable) sono in `js/config.js`: è corretto che stiano
  lì. Le chiavi `secret`/`service_role` non vanno mai nel codice né in chat.
- **Google Calendar** tramite **Google Apps Script** (`google-apps-script/Calendario.gs`), che
  gira gratis nell'account Google del proprietario ogni 15 minuti. Nessuna Edge Function.
- Il progetto Supabase gratuito va in pausa dopo 7 giorni di inattività (si riattiva dalla dashboard).

### File

| File | Contenuto |
|---|---|
| `index.html` | pagina dell'app: accesso, barra in alto, vista, navigazione in basso, dialogo password |
| `js/app.js` | interfaccia e logica: viste come stringhe HTML, eventi delegati su `#view` |
| `js/backend.js` | accesso ai dati: `supabaseBackend` e `demoBackend` (in memoria), stessa interfaccia |
| `js/config.js` | URL e chiave pubblica Supabase (vuoti = modalità demo) |
| `css/style.css` | stile mobile-first, chiaro/scuro automatico (palette del prototipo) |
| `guida.html` | guida per i familiari |
| `supabase/schema.sql` | schema completo, **già eseguito in produzione** |
| `google-apps-script/Calendario.gs` | script del calendario (copia di riferimento: quello vero vive su script.google.com) |
| `google-apps-script/appsscript.json` | manifest dello script (fuso orario Europe/Rome, V8) |
| `serve.ps1` | server statico locale in PowerShell (`-Port 8081`), dal vecchio ambiente Windows: su Linux si usa `python3 -m http.server` |

### Database (tabelle `public`)

- `members`: `email` (chiave, minuscolo), `display_name`. **Allowlist**: solo chi è qui vede i dati.
  Si modifica solo da SQL Editor / Table Editor.
- `settings`: una riga sola (`id = true`): `volume_l` e, per `bromo`/`ph`/`alk`, colonne
  `_min`, `_max`, `_low`, `_high` (testi "cosa fare se è basso/alto").
- `tasks`: `id, name, every_days, notes, last_done, gcal_event_id, created_at`.
- `entries`: `id, type ('misura'|'attivita'|'trattamento'), at, bromo, ph, alk, task_id,
  task_name, prev_last_done, product, qty, unit ('g'|'ml'|'pastiglie'|'misurini'), note,
  created_by (email, default dal JWT), created_at`. Le voci non si modificano: si eliminano.
- Funzioni: `is_member()` (security definer), `current_email()`, `task_done(p_task)` (RPC del
  tasto "Fatto": inserisce la voce e aggiorna `last_done` insieme).
- Trigger `entries_after_delete`: eliminando l'esecuzione più recente di un'attività,
  `last_done` torna alla precedente (annulla un "Fatto" sbagliato).
- RLS su tutte le tabelle: solo utenti autenticati presenti in `members`; grant espliciti ad
  `authenticated`, revocati ad `anon` (una GET anonima risponde **401 42501** se la tabella
  esiste, **404 PGRST205** se non esiste).

## Funzioni presenti

- **Oggi**: ultimi valori con stato (Nell'intervallo / Basso / Alto), indicazioni quando un
  valore è fuori intervallo, attività in scadenza entro 7 giorni o in ritardo.
- **Registra**: misura (valori letti sul fotometro Lovibond Scuba3s, virgola accettata) e
  prodotto aggiunto (suggerimenti dai prodotti già usati).
- **Attività**: elenco per scadenza, "Fatto", creazione/modifica/eliminazione, idee di nomi.
- **Storico**: grafico SVG per parametro (ultime 60 misure, fascia obiettivo, punti fuori
  intervallo in rosso), registro con autore ed "Elimina", "Mostra altre".
- **Opzioni** (nella barra si chiama così perché "Impostazioni" non ci stava a 375 px):
  volume vasca, minimo/massimo/indicazioni per parametro.
- "Password" in alto per cambiare la propria password. `?demo` forza la modalità demo.
- **Calendario**: per ogni attività un evento di un giorno intero `SPA: <nome>` alla prossima
  scadenza nel calendario "SPA"; spostato dopo un "Fatto", tolto se l'attività è eliminata.
  Lo script riconosce i propri eventi da un tag nascosto (`diarioSpaTaskId`), salva l'ID in
  `tasks.gcal_event_id`, entra in Supabase con un **utente dedicato presente in `members`**
  (credenziali nelle proprietà dello script) e si ferma se quell'utente non è abilitato.
  Le notifiche le imposta ciascun familiare sul calendario "SPA" (eventi di tutto il giorno).

## Decisioni prese (e perché)

- **Nessun intervallo o dosaggio predefinito nel codice**: li inserisce il proprietario dal
  manuale della SPA e dalle etichette dei prodotti. Nemmeno la demo ne ha.
- **Niente analisi d'immagine**: le misure si leggono sul fotometro Scuba3s (bromo 0,2–13,5 mg/l).
- **Accesso email + password**, non magic link (che la specifica iniziale prevedeva): scelta
  dell'utente, come in Canti per la messa; evita i limiti di invio email di Supabase e funziona
  dall'app aggiunta alla schermata Home.
- **Apps Script invece di service account + Edge Function** (previsti dalla specifica): l'utente
  non voleva usare Google Cloud Console; in più gli eventi creati dall'account del proprietario
  fanno arrivare normalmente le notifiche agli iscritti. Ritardo massimo ~15 minuti, accettato.
- L'app Lovibond PoolAssistant è stata valutata e scartata come gestionale principale.
- Aggiornamento dati: ricarica quando si torna sull'app (`visibilitychange`), niente realtime.

## Come lavorare su questo progetto

- **Ambiente Linux** (dal 16/12/2026; prima era Windows): shell bash, `git`, `python3` e la CLI
  `gh` disponibili; Node non installato.
- Provare in locale con `python3 -m http.server 8081 --bind 127.0.0.1` (configurazione
  `diario-spa` in `.claude/launch.json`, che non è nel repository) su
  `http://localhost:8081/?demo` (dati di esempio, non si toccano quelli veri). Il codice di Apps Script si può controllare nel browser
  con `new Function(...)` e stub di `Session`/`Utilities`.
- **Pubblicare** = commit + `git push origin main`; GitHub Pages aggiorna in 1–2 minuti.
- **A ogni rilascio di JS/CSS aggiornare la versione `?v=AAAA.MM.GG`** in tutti gli indirizzi dei
  file locali (`index.html`, `guida.html`, import in `js/app.js`). Versione attuale: `2026.10.14`.
- **Modifiche al database**: nuovo file in `supabase/migrations/` (cartella ancora da creare,
  numerare da `001`) e aggiornare anche `schema.sql`. L'utente esegue l'SQL nel SQL Editor del
  progetto **Diario SPA** (attenzione: in passato vi è stato eseguito per errore lo schema di
  Canti, poi ripulito). **Pubblicare solo dopo la sua conferma.**
- Lo script Apps Script vero sta nell'account Google dell'utente: dopo una modifica a
  `Calendario.gs` l'utente deve ricopiarlo su script.google.com.
- **Commit**: messaggi in italiano, con riga `Co-Authored-By`.
- **Stile del codice**: italiano nei commenti e nei testi, funzioni piccole, nessun framework.

## Preferenze dell'utente

- Quando fa una **domanda**, rispondere e proporre, senza iniziare a modificare il codice.
- Apprezza proposte con una raccomandazione chiara e domande numerate a cui rispondere in breve.
- Non chiedere né accettare in chat password, chiavi secret o file di chiave.

## Stato e cose in sospeso

- In produzione: schema eseguito, utente del proprietario creato e abilitato, accesso provato
  con successo, sito pubblicato.
- **Da verificare con l'utente**: se lo script Apps Script è stato installato e gli eventi
  compaiono nel calendario "SPA"; se le notifiche arrivano ai familiari; se gli intervalli in
  Opzioni e i familiari sono stati inseriti.
- Possibili sviluppi (dalla specifica): importazione delle misure dal CSV esportato da
  PoolAssistant (formato da verificare); calcolo delle dosi in base al volume della vasca, con
  regole definite dal proprietario per ciascun prodotto.
