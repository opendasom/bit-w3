# Bit Web3

The browser explorer and Web3 development tools for [Bit](https://github.com/opendasom/bit), an open protocol for verifiable source history.

This repository includes `bit` as a Git submodule. The web app consumes the canonical `BitRegistry` ABI from that submodule so the CLI and Web3 client use the same protocol artifact.

## Clone and run

```bash
git clone --recurse-submodules https://github.com/opendasom/bit-w3.git
cd bit-w3
npm ci
cp .env.example .env.local
npm run dev
```

For an existing checkout, initialize the protocol submodule with:

```bash
git submodule update --init --recursive
```

The development server expects a local IPFS API at `http://127.0.0.1:5001` and proxies it through `/ipfs-api`. Configure the chain, registry contract, and IPFS gateway in `.env.local` or through the explorer's Connection menu.

To seed an empty local registry after starting Anvil, IPFS, and deploying the contract from the `bit` submodule:

```bash
npm run anvil:seed
```

## Verification

```bash
npm run format:check
npm run typecheck
npm test
npm run build
```

## Project governance

All documentation, issues, security reports, and other contributions for Bit Web3 are managed through the canonical [`opendasom/bit`](https://github.com/opendasom/bit) repository. Please do not open project documentation or contribution threads here:

- [Documentation](https://github.com/opendasom/bit#readme)
- [Issues and feature requests](https://github.com/opendasom/bit/issues)
- [Contributing guide](https://github.com/opendasom/bit/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/opendasom/bit/blob/main/SECURITY.md)

## License

Bit Web3 is distributed under the [Bit repository's MIT License](https://github.com/opendasom/bit/blob/main/LICENSE).
