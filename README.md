# HKMF – plánování hudebního klubu

Stránka pro plánování akcí hudebního klubu 1. soukromého jazykového gymnázia:
akce a úkoly, prostory (výběr / vyřazení, fotky), program akcí (písně, proslovy, scénky, poznámky),
výsledky ankety a nápady.

- **Prohlížení:** kdokoli s odkazem, bez přihlášení. Změny se zobrazují živě.
- **Úpravy:** tlačítko *Upravit* vpravo nahoře a heslo klubu.

## Jak to funguje

- Celá stránka je jeden soubor `index.html` na GitHub Pages.
- Data jsou v Supabase projektu **HKMF**, tabulka `docs` (jeden řádek = jedna položka, data v JSON).
- Čtení je veřejné, zápis jde jen přes funkce `save_doc` / `delete_doc`, které ověřují heslo
  (uložené jako bcrypt hash v tabulce `secret`).
- Jména z ankety jsou v tabulce `private_docs` a čtou se jen s heslem (`get_private`).
- Živé změny přes Supabase Realtime.

## Změna hesla

Supabase → projekt HKMF → SQL Editor:

```sql
update public.secret
set pass_hash = extensions.crypt('NOVE-HESLO', extensions.gen_salt('bf'))
where id = 1;
```
