# CRONIX Web3 Staking App

Vite + React + TypeScript staking dApp scaffold with:

- Near reference page coverage for `Home`, `Staking`, and `Validators`
- XRPL-inspired light and dark token-based theme
- RainbowKit wallet connection (`wagmi` + `viem`)
- Hybrid architecture with mock adapters ready to swap to real chain/API integrations

## Run

1. Install dependencies
   - `npm install`
2. Configure environment
   - `cp .env.example .env`
   - Set `VITE_WALLETCONNECT_PROJECT_ID`
3. Start local server
   - `npm run dev`

## Folder Structure

- `src/app` - providers, router, app shell
- `src/features` - feature modules (`home`, `staking`, `validators`, `theme`, `wallet`)
- `src/entities` - shared domain types
- `src/services` - adapters and mock data
- `src/shared` - reusable UI and styles

## Integration Notes

- `src/services/adapters` contains contract/API interfaces and mock implementations.
- Replace mock classes with real chain/API clients without changing page components.
