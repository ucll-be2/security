# Extra: externe authenticatieserver

Dit project demonstreert hoe Spring Security kan worden geconfigureerd om een externe authenticatieserver te gebruiken.
In dit geval wordt Authentik gebruikt als de externe authenticatieserver.

Authentik en de bijhorende PostgreSQL database kan je
opstarten met behulp van Docker Compose. Hiervoor is een `docker-compose.yml` bestand voorzien in de root van dit project.

Start Authentik en de database met het volgende commando:

```bash
docker compose up -d
```

Achteraf kan je Authentik stoppen en verwijderen met het volgende commando:

```bash
docker compose down -v
```

Authentik is reeds geconfigureerd met de volgende gebruikers:

- De beheerdersaccount, hiermee log je in op http://localhost:9000
om Authentik te beheren:
  - gebruikersnaam: `akadmin`
  - wachtwoord: `akadmin`
- De `editor`, deze mag alle requests van onze applicatie uitvoeren:
  - gebruikersnaam: `editor`
  - wachtwoord: `i am the editor`
- De `reader`, deze mag enkel GET requests uitvoeren:
  - gebruikersnaam: `reader`
  - wachtwoord: `i am the reader`

De Spring Boot applicatie is bereikbaar via
http://localhost:8080 en Authentik is bereikbaar
via http://localhost:9000.

## Testen via Swagger UI

Je kan in Swagger UI (http://localhost:8080/swagger-ui/index.html) inloggen
via de knop "Authorize" rechtsboven. Alle nodige gegevens
zijn reeds ingevuld, dus je kan hierna gewoon op "Authorize" klikken. Log dan in met de `editor` of `reader` gebruiker. Klik daarna op "Close" en dan kan
je de endpoints testen. Als je van gebruiker wil wisselen
klik je terug op "Authorize" en dan op "Logout". Log jezelf ook uit via http://localhost:9000 (rechtsboven op het bolletje klikken en "Sign out current user" kiezen). Daarna kan je terug inloggen met een andere gebruiker.

## Testen via Bruno

Ga in Bruno naar de map "20-Extra-ExternalAuth". Als je
nu een request uitvoert in die map zal er de eerste keer
gevraagd worden om in te loggen. Als je van gebruiker wil
wisselen ga je terug naar de map "20-Extra-ExternalAuth" en kies je de "Auth" tab. Klik onderaan op "Clear Cache".
