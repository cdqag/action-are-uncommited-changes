# Are Uncommited Changes?

![GitHub License](https://img.shields.io/github/license/cdqag/action-are-uncommited-changes)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/cdqag/action-are-uncommited-changes/release.yaml?branch=master)
![GitHub Release](https://img.shields.io/github/v/release/cdqag/action-are-uncommited-changes)

Composite action to check if are there any uncommited changes.

```yaml
steps:
  - name: Are uncommited changes?
    id: changes
    uses: cdqag/action-are-uncommited-changes@v1

  - if: ${{ steps.changes.outputs.number }}
    name: Do something
    run: |
      echo "There are ${steps.changes.outputs.number} uncommited changes"

```

## Outputs

* `number`

    Number of changes

## About Creator

![CDQ Logo](https://www.cdq.com/themes/custom/gavias_nonid/logo.svg)

This action has been created and is maitained by [CDQ - Data Quality Solutions &amp; Services for Master Data](https://www.cdq.com/).

## License

This project is licensed under the Apache-2.0 License. See the [LICENSE](LICENSE) file for details.
