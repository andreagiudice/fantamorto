I’ll map the repository structure and app behavior, then draft a README that matches what the project actually contains.

Find files matching `*`

Read , lines 1 to 220
Completed with input: {
  "path": "C:\\Users\\a.giudice\\fantamorto\\index.html",
  "view_range": [
    1,
    220
  ]
}

Read , lines 221 to 479
Completed with input: {
  "path": "C:\\Users\\a.giudice\\fantamorto\\index.html",
  "view_range": [
    221,
    479
  ]
}

## README consigliato

Puoi usare questo contenuto come `README.md`:

```markdown
# Fantamorto

Fantamorto è una web app responsive per gestire un campionato a squadre basato sui personaggi selezionati dagli utenti e sui personaggi realmente deceduti.

L'app permette di:

- creare e eliminare squadre;
- selezionare personaggi divisi per ruolo;
- registrare l'età dei personaggi al momento della morte;
- calcolare automaticamente i punteggi;
- consultare la classifica per edizione;
- cercare personaggi tra tutte le squadre;
- verificare i dati anagrafici attraverso Wikidata;
- consultare l'albo d'oro e le statistiche all-time;
- condividere aggiornamenti in tempo reale tra più browser tramite Supabase.

## Struttura del progetto

- `index.html` — applicazione completa, inclusi HTML, CSS e JavaScript.
- `logo fantamorto.jpeg` — logo mostrato nell'intestazione.

Non sono presenti build tool, framework o dipendenze da installare localmente.

## Utilizzo

### Apertura diretta

Apri `index.html` con il browser.

### Server locale

Per un'esecuzione più affidabile, avvia un semplice server nella cartella del progetto:

```bash
python -m http.server 8000
```

Quindi visita:

```text
http://localhost:8000
```

## Configurazione Supabase

L'app usa Supabase per persistere le squadre e aggiornare la classifica in tempo reale.

La tabella attesa dal codice si chiama `teams` e dovrebbe avere questa struttura:

```sql
create table teams (
  id text primary key,
  name text not null,
  edition text not null,
  picks jsonb not null default '{}'::jsonb
);
```

È inoltre necessario abilitare Supabase Realtime sulla tabella `teams`.

## Configurazione locale

Nel file `index.html`, nella sezione script, sostituire i valori:

```javascript
const SUPABASE_URL = "https://your-project.supabase.co";
const SUPABASE_ANON_KEY = "your-anon-key";
```

La chiave anonima è intesa per essere utilizzata nel browser. Proteggere i dati con le Supabase RLS policies, evitando in ogni caso di inserire service-role key o segreti nel file.

## Edizioni

Sono disponibili quattro edizioni:

| Edizione | Etichetta |
|---|---|
| 2023 | Roma 2023-2024 |
| 2024 | Nusco 2024-2025 |
| 2025 | Roma 2025-2026 |
| 2026 | Magliano 2026-2027 |

L'edizione selezionata viene memorizzata nel `localStorage` del browser.

Le edizioni storiche possono utilizzare:

- personaggi registrati;
- punteggi calcolati automaticamente;
- un punteggio finale manuale;
- una modifica manuale del nome della squadra.

## Sistema di punteggio

Ogni personaggio viene assegnato a un ruolo con un moltiplicatore:

| Ruolo | Moltiplicatore |
|---|---:|
| Capitano | ×3 |
| Patriota | ×2 |
| Così giovane! | ×2 |
| Scusate il ritardo | ×2 |
| Quota rosa | ×1 |
| Oh Noooo | ×1 |

Il punteggio viene calcolato con:

```text
(100 - età alla morte) × moltiplicatore del ruolo
```

Il risultato minimo è zero.

## Funzioni esterne

### Wikidata

L'app interroga Wikidata per:

- recuperare immagini dei personaggi;
- verificare la presenza di una data di morte;
- calcolare approssimativamente l'età tramite la data di nascita e quella di morte.

Le immagini dei personaggi provengono da Wikimedia Commons attraverso Wikidata.

È necessaria una connessione internet perché Supabase, Wikidata e Wikimedia non sono dipendenze locali.

## Crediti

- Regole: Emanuele & Marco
- Sviluppo: App creata dal Giaguaro
```
