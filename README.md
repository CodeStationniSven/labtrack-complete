# LabTrack - Complete Archive (All Versions)

**Owner:** @CodeStationniSven
**Archive ID:** `COMPLETE-20261205-ARCHIVE`
**Assembled:** 2026-12-05
**Contains:** 14 labtrack versions + complete backend and frontend source

---

## About this archive

This repository contains **the entire LabTrack project history** - every version folder preserved intact, along with complete backend (.NET 8) and frontend (React + Vite + TS) source.

Unlike the iteration repos in the LABTRACK-IS organization, this is a **consolidated master archive** stored under the project owner's personal account for permanent reference.

## Folder structure

Each `labtrack X` folder is a self-contained project:

    labtrack X/
      backend/        - .NET 8 C# source
      frontend/       - React + Vite + TypeScript source
      README.md       - version-specific docs
      CHANGELOG-*.md  - version-specific changelog

## Version folders included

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

## Aggregate inventory (across all versions)

| Component | Total |
|-----------|-------|
| Versions included | 14 |
| Backend controllers | 409 |
| Backend services | 238 |
| Backend entities | 448 |
| EF migrations | 135 |
| C# source files | 0 |
| TS/TSX source files | 910 |

## Per-version breakdown

| Version | Ctrl | Svc | Ent | Mig | C# | TS |
|---------|------|-----|-----|-----|-----|-----|
| labtrack 1 | 29 | 17 | 32 | 5 | 0 | 81 |
| labtrack 10 | 29 | 17 | 32 | 10 | 0 | 55 |
| labtrack 11 | 29 | 17 | 32 | 10 | 0 | 55 |
| labtrack 12 | 30 | 17 | 32 | 10 | 0 | 56 |
| labtrack 13 | 30 | 17 | 32 | 10 | 0 | 55 |
| labtrack 14 | 30 | 17 | 32 | 10 | 0 | 55 |
| labtrack 2 | 29 | 17 | 32 | 10 | 0 | 81 |
| labtrack 3 | 29 | 17 | 32 | 10 | 0 | 76 |
| labtrack 4 | 29 | 17 | 32 | 10 | 0 | 77 |
| labtrack 5 | 29 | 17 | 32 | 10 | 0 | 77 |
| labtrack 6 | 29 | 17 | 32 | 10 | 0 | 78 |
| labtrack 7 | 29 | 17 | 32 | 10 | 0 | 54 |
| labtrack 8 | 29 | 17 | 32 | 10 | 0 | 55 |
| labtrack 9 | 29 | 17 | 32 | 10 | 0 | 55 |

## How to work with a specific version

### Backend

    cd "labtrack X/backend/LabTrack.CSharp/src/LabTrack.Api"
    dotnet restore
    dotnet run

### Frontend

    cd "labtrack X/frontend"
    npm install
    npm run dev

## Important notes

- **Secrets are excluded** - `appsettings.Development.json`, `.env`, `*.pfx`, `*.pem`, etc. are not tracked
- **Build artifacts excluded** - `bin/`, `obj/`, `node_modules/`, `dist/` are not tracked
- **To run**: copy `appsettings.Example.json` to `appsettings.Development.json` and fill in your own values
- **Nested git folders**: each version was previously a separate git repo; nested `.git` folders are backed up as `.git_backup_for_monorepo`

## Origin

Individual version repos: https://github.com/LABTRACK-IS

This archive preserves everything under `@CodeStationniSven` as the complete reference.

---

Archive assembled 2026-12-05 13:56:30
