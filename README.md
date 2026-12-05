# LabTrack - Complete Archive (All Versions)

**Owner:** @CodeStationniSven
**Assembled:** 2026-12-05
**Contains:** 14 labtrack versions (backend + frontend source)

---

## About

Consolidated master archive of the entire LabTrack project history. Each version folder is intact and self-contained.

## Version folders

- `labtrack 1/`
- `labtrack 10/`
- `labtrack 11/`
- `labtrack 12/`
- `labtrack 13/`
- `labtrack 14/`
- `labtrack 2/`
- `labtrack 3/`
- `labtrack 4/`
- `labtrack 5/`
- `labtrack 6/`
- `labtrack 7/`
- `labtrack 8/`
- `labtrack 9/`

## Aggregate inventory

| Component | Total |
|-----------|-------|
| Versions | 14 |
| Backend controllers | 409 |
| Backend services | 238 |
| Backend entities | 448 |
| EF migrations | 135 |
| C# source files | 5677 |
| TS/TSX source files | 910 |

## Per-version breakdown

| Version | Ctrl | Svc | Ent | Mig | C# | TS |
|---------|------|-----|-----|-----|-----|-----|
| labtrack 1 | 29 | 17 | 32 | 5 | 467 | 81 |
| labtrack 10 | 29 | 17 | 32 | 10 | 350 | 55 |
| labtrack 11 | 29 | 17 | 32 | 10 | 350 | 55 |
| labtrack 12 | 30 | 17 | 32 | 10 | 352 | 56 |
| labtrack 13 | 30 | 17 | 32 | 10 | 352 | 55 |
| labtrack 14 | 30 | 17 | 32 | 10 | 352 | 55 |
| labtrack 2 | 29 | 17 | 32 | 10 | 459 | 81 |
| labtrack 3 | 29 | 17 | 32 | 10 | 459 | 76 |
| labtrack 4 | 29 | 17 | 32 | 10 | 459 | 77 |
| labtrack 5 | 29 | 17 | 32 | 10 | 459 | 77 |
| labtrack 6 | 29 | 17 | 32 | 10 | 459 | 78 |
| labtrack 7 | 29 | 17 | 32 | 10 | 459 | 54 |
| labtrack 8 | 29 | 17 | 32 | 10 | 350 | 55 |
| labtrack 9 | 29 | 17 | 32 | 10 | 350 | 55 |

## How to run a version

### Backend

    cd "labtrack X/backend/LabTrack.CSharp/src/LabTrack.Api"
    dotnet restore
    dotnet run

### Frontend

    cd "labtrack X/frontend"
    npm install
    npm run dev

## Notes

- Secrets excluded (`.env`, `appsettings.Development.json`, `*.pfx`, etc.)
- Build artifacts excluded (`bin/`, `obj/`, `node_modules/`, `dist/`)
- Large binaries excluded (`*.exe`, `*.msi`, `cloudflared.exe`)
- To run: copy `appsettings.Example.json` to `appsettings.Development.json`

## Origin

Individual version repos: https://github.com/LABTRACK-IS

---

Archive assembled 2026-12-05 14:01:49
