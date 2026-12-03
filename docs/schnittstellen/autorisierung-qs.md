---
title: Autorisierung Quellsysteme
tags: 
- Informativ
---

# API-Autorisierung für Quellsysteme

Bei Quellsystemen (Client-Anwendung) authentifiziert und autorisiert der Schulconnex-Server
die Client-Anwendung und nicht einen Benutzer. Hierfür verwenden Client-Anwendungen den
OAuth 2.0 Client Credentials Flow ([OAuth 2.0 RFC 6749 „The OAuth 2.0 Authorization Framework“,
Abschnitt 4.4][1]), bei dem eine Client-Anwendung ihre Client-ID und das dazugehörige Client Secret
verwendet, um sich zu authentifizieren und einen Access Token zu erhalten. Bei dem Access Token
handelt es sich um eine Zeichenkette, welche von den Client-Anwendungen bei den darauffolgenden
HTTP-Anfragen gegen die REST-API im Authorization-Header verwendet wird.

[1]: https://datatracker.ietf.org/doc/html/rfc6749#section-4.4

```mermaid
sequenceDiagram
  autonumber
  participant Q as Quellsystem
  participant Auth as Autorisierungsserver
  participant API as Schulconnex REST API
  Q->>Auth: Client-ID + Client Secret
  Auth->>Auth: Validierung
  Auth->>Q: Access Token
  Q->>API: Anfrage mit Access Token
  API->>API: Prüfung des Sicherheitskontexts
  API->>Q: Antwort
```

## Sicherheitskontexte

Ein Zugriff auf die Quellsysteme-API ist in zwei unterschiedlichen Sicherheitskontexten möglich.
Welcher Sicherheitskontext gilt, ergibt sich aus dem Access Token, das für das Quellsystem
ausgestellt wird. Die Sicherheitskontexte sind unabhängig davon, mit welchem Verfahren sich das
Quellsystem authentifiziert.

Aufruf im **Sicherheitskontext eines Mandanten**. Das Quellsystem hat Zugriff auf die Daten des
Mandanten, für den das Access Token ausgestellt wurde, sowie auf Daten, die über Sichtfreigaben
für die eigene Organisation freigegeben wurden. Beim Erstellen von Datensätzen übernimmt der
Schulconnex-Server den Mandanten und die Organisation aus dem Access Token. Dies ist der
Standard-Zugriff für Quellsysteme.

Aufruf im **Sicherheitskontext des Systems**. Das Quellsystem kann organisationsübergreifend auf
die Daten aller Mandanten des Schulconnex-Servers zugreifen. Dieser Sicherheitskontext wird von
Quellsystemen genutzt, die schulübergreifend agieren, beispielsweise bei einer Vollsynchronisation
zwischen zwei Schulconnex-Servern. Ob ein Schulconnex-Server Access Token für diesen
Sicherheitskontext ausstellt, entscheidet der Betreiber. Hinweise zum Arbeiten in diesem
Sicherheitskontext enthält der Praxisleitfaden
„[Synchronisation im Systemkontext](../praxisleitfaden/ablauf-synchronisation-systemkontext.md)“.
