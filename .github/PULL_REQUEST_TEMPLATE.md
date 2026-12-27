# Pull Request

## Summary

Describe the change and the motivation behind it.

## Type of Change

- [ ] Bug fix
- [ ] Feature / modeling improvement
- [ ] Documentation / README update
- [ ] Dependency or CI/security update
- [ ] Refactor / cleanup

## Verification Checklist

- [ ] Re-executed `urban-aqi-prediction.ipynb` cleanly (`0` errors, `0` warnings) if notebook code changed
- [ ] `ruff check .` passes
- [ ] `pyrefly check` passes with `0` errors
- [ ] `python -m unittest discover -s tests -v` passes
- [ ] Markdown files pass Markdownlint (if edited)
- [ ] Exported charts in `visualizations/` and `model/` artifacts updated if applicable
