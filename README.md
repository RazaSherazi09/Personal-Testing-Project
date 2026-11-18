# Personal Testing Project

A personal experimentation laboratory and modular test harness for algorithmic evaluation, data structures, and micro-benchmarks.

## Project Structure

```text
├── benchmarks/         # Performance benchmarks and metric records
├── src/
│   ├── modules/        # Modular algorithm routines and utility functions
│   └── index.js        # Core library exports
├── tests/              # Verification suites and assertions
├── CHANGELOG.md        # Cumulative evolution notes
└── package.json        # Project metadata
```

## Features

- **Algorithmic Modules**: Core matrix operations, sorting routines, binary search, LRU caching, and priority queues.
- **Micro-benchmarks**: Automated timing and memory footprint measurements stored in `benchmarks/results.json`.
- **Validation Harness**: Self-contained test assertions across boundary conditions and edge cases.

## Usage

```bash
# Run unit test harness
npm test

# Run micro-benchmarks
npm run benchmark
```

## License

MIT
