# Giełda – dashboard wskaźników (Architekt Kapitału)

Aplikacja FastAPI + SQLite + SVG pokazująca wskaźniki z lekcji w stylu skryptów TradingView.

## Uruchomienie
    cp .env.example .env   # wpisz klucz FRED
    docker-compose up -d --build
    # http://localhost:8080

Dane: FRED API (klucz w `.env`) oraz Yahoo Finance. Odświeżanie o 7:00 i 19:00 (Europe/Warsaw).
Panele: Skaner płynności v2, EFFR/IORB, SOFR/EFFR, krzywa rentowności, Indeks Makro PRO, MOVE, GT Macro Engine.
