# Setting up Locally

## Requirements
- .NET
- Node.js & npm
- IDE for C# (not required, but recommended to use JetBrains Rider)
- add more if I missed any

## Steps
### To Boot the Frontend
1. In Fretty/frontend/:
``` bash
npm install
npm start
```

### To Boot the Backend
2. build Fretty.http in Rider or other application. (elaborate later)

## Setting up through Docker

1. Ensure Docker Desktop is open and ready
2. In Fretty/frontend:
``` bash
docker compose build
```
This may take a while on the first run, if it takes more than 1000ms, comment out the clean cache line and rerun.
Once this is built, run: 

``` bash
docker compose up
```
