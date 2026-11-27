# token-cost-estimator

[![PyPI version](https://img.shields.io/pypi/v/trysac-token-cost-estimator)](https://pypi.org/project/trysac-token-cost-estimator/)
[![License: MIT](https://img.shields.io/pypi/l/trysac-token-cost-estimator)](LICENSE)
[![CI](https://github.com/Trysac/u003-token-cost-estimator/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u003-token-cost-estimator/actions/workflows/ci.yml)

Estimate tokens and cost of an LLM request before sending it, from a dated, overridable pricing table with cached-input and cache-write rates, Decimal only

## Problem

Before sending a request to a hosted LLM, a developer often needs to know roughly how many tokens
it holds and what it will cost, for example to enforce a budget or pick a cheaper model. Today
that usually means hard-coding per-token prices in application code, using floats for money, and
forgetting that cached input and cache writes are billed at different rates. This package prices
a request from a versioned, dated pricing table using `Decimal` only, stamps every estimate with
the table version and date, and lets you load your own table instead of the bundled one. The
default token count is a heuristic (about four characters per token) that undercounts CJK text
and code; long-context tiers, batch discounts, image or audio tokens and per-message overhead are
not modeled.

## Install

```sh
pip install trysac-token-cost-estimator
# or
uv add trysac-token-cost-estimator
```

Requires Python 3.10 or newer. No runtime dependencies.

## Usage

```python
from token_cost_estimator import PricingTable, UnknownModelError, estimate

# Your own dated table; prices are per million tokens and never pass through float.
table = PricingTable.from_json(
    {
        "schema": 1,
        "version": "example-1",
        "as_of": "2026-11-01",
        "currency": "USD",
        "models": [
            {
                "provider": "example",
                "model": "demo-model",
                "input_per_mtok": "3",
                "output_per_mtok": "15",
                "cached_input_per_mtok": "0.30",
                "context_window": 200000,
                "source": "https://example.com/pricing",
            }
        ],
    }
)

result = estimate(
    "x" * 4000,  # the default heuristic counts ceil(4000 / 4) = 1000 tokens
    provider="example",
    model="demo-model",
    table=table,
    expected_output_tokens=500,
    cached_input_tokens=600,
)
print(result.input_tokens)  # 1000
print(result.input_cost)  # 0.001200
print(result.cached_cost)  # 0.000180
print(result.output_cost)  # 0.007500
print(result.total)  # 0.008880
print(result.currency)  # USD
print(result.table_version)  # example-1
print(result.as_of)  # 2026-11-01

try:
    table.get("example", "demo-modl")
except UnknownModelError as exc:
    print(exc.code)  # unknown_model
    print(exc.suggestions[0])  # demo-model
```

The bundled table is available as `PricingTable.bundled()`; verify its prices against each row's
`source` URL before relying on them, or load your own with `PricingTable.load(path)`.

## Documentation

- [Architecture](docs/ARCHITECTURE.md) and [decisions](docs/decisions/)
- [Testing](docs/TESTING.md) and [security](docs/SECURITY.md)
- [Project record](docs/PROJECT.md) and [stack](docs/STACK.md)
- [Changelog](CHANGELOG.md) and [contributing guide](CONTRIBUTING.md)

## License

[MIT](LICENSE) (c) 2026 Miguel Gomez
