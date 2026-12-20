# awesome-localization

Localization resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [www.w3.org/International](https://www.w3.org/International/)
- [projectfluent.org](https://projectfluent.org/)
- [weblate.org](https://weblate.org/)
- [www.gnu.org/software/gettext](https://www.gnu.org/software/gettext/)

## Practical comparison

Send three strings with placeholders through a translation round trip. Reject translations that drop an argument.

Compare locale fallback and translator context using a message catalog and a spreadsheet.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
