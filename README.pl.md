# PortalForge

[![.NET Version](https://img.shields.io/badge/.NET-8.0-512BD4)](https://dotnet.microsoft.com/)
[![Nuxt Version](https://img.shields.io/badge/Nuxt-3-00DC82)](https://nuxt.com/)
[![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-red)](LICENSE)

> Wewnętrzny portal intranetowy - MVP

[🇬🇧 English version](README.md)

## Live Demo

- **Frontend**: [https://krablab.pl/portalforge/fe/](https://krablab.pl/portalforge/fe/dashboard)
- **Backend API (Swagger)**: [https://krablab.pl/portalforge/be/swagger/index.html](https://krablab.pl/portalforge/be/swagger/index.html)

## O projekcie

PortalForge to portal intranetowy służący do zarządzania strukturą organizacyjną, urlopami, wnioskami oraz komunikacją wewnętrzną w firmie.

### Główne funkcjonalności

- **Autoryzacja** - Supabase Auth z weryfikacją email i kontrolą dostępu opartą na rolach
- **Struktura organizacyjna** - Hierarchia działów z wizualizacją (drzewo, karty, lista)
- **Zarządzanie urlopami** - Kalendarz zespołu, zastępstwa, wykrywanie konfliktów, powiadomienia email
- **System wniosków** - Konfigurowalne szablony, wieloetapowe zatwierdzanie, quizy
- **Newsy i wydarzenia** - Publikacja z kategoriami, hashtagami i kalendarzem
- **Powiadomienia** - Real-time notifications z integracją email
- **Internal Services** - Katalog wewnętrznych narzędzi
- **AI Chat** - Asystent do wsparcia użytkowników

## Stos technologiczny

| Warstwa | Technologie |
|---------|-------------|
| Backend | .NET 8, ASP.NET Core, EF Core, PostgreSQL (Supabase) |
| Architektura | Clean Architecture + CQRS (MediatR) |
| Frontend | Nuxt 3, Vue 3, TypeScript, Pinia, Tailwind CSS |
| Auth | Supabase Auth |
| Testy | xUnit, Vitest, Playwright |

## Szybki start

### Wymagania

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js 22.x LTS](https://nodejs.org/)
- [Konto Supabase](https://supabase.com/)

### Instalacja

```bash
git clone https://github.com/Vesperino/PortalForge.git
cd PortalForge
```

### Konfiguracja

Utwórz pliki `.env`:

**Frontend** (`frontend/.env`):
```env
NUXT_PUBLIC_SUPABASE_URL=your_supabase_url
NUXT_PUBLIC_SUPABASE_KEY=your_supabase_anon_key
```

**Backend** (`backend/PortalForge.Api/.env`):
```env
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
CONNECTION_STRING=your_postgresql_connection_string
```

### Uruchomienie

**Backend:**
```bash
cd backend/PortalForge.Api
dotnet restore
dotnet run
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

## Komendy

### Backend

| Komenda | Opis |
|---------|------|
| `dotnet build` | Zbuduj projekt |
| `dotnet test` | Uruchom testy |
| `dotnet ef migrations add <Name>` | Nowa migracja |
| `dotnet ef database update` | Zastosuj migracje |

### Frontend

| Komenda | Opis |
|---------|------|
| `npm run build` | Build produkcyjny |
| `npm run test` | Testy jednostkowe |
| `npm run test:e2e` | Testy E2E |
| `npm run lint` | Sprawdź kod |

## Struktura projektu

```
PortalForge/
├── backend/
│   ├── PortalForge.Api/            # REST API
│   ├── PortalForge.Application/    # Use cases (CQRS)
│   ├── PortalForge.Domain/         # Encje i logika domenowa
│   └── PortalForge.Infrastructure/ # Dostęp do danych
├── frontend/                        # Aplikacja Nuxt 3
│   ├── components/
│   ├── composables/
│   ├── pages/
│   └── stores/
└── .ai/                             # Dokumentacja
```

## Licencja

All Rights Reserved

---

**Status**: MVP w rozwoju
