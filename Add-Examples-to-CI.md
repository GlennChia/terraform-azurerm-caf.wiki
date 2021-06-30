At this steps, assuming that `apply` is successful for the examples defined, add these examples to the CI.

# Add examples to CI

The CI files that are relevant for this example are:

1. master-100-testcases.json
2. master-standalone-tf13.yaml
3. master-standalone-tf14.yaml
4. master-standalone-tf15.yaml

Add the path to the relevant examples in the CI. An example for one of the YAML files for the consumption budget is:

```yaml
# truncated
jobs:
  examples:
    name: examples
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
          config_files: [
            # truncated
            "consumption_budget/100-consumption-budget-rg",
            "consumption_budget/101-consumption-budget-subscription",
            "consumption_budget/102-consumption-budget-rg-alerts",
            "consumption_budget/103-consumption-budget-subscription-alerts",
            # truncated
          ]
```