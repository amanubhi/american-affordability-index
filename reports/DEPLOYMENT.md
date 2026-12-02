# Publication record

The public dashboard is hosted on GitHub Pages, from this repository.

- Public URL: https://amanubhi.github.io/american-affordability-index/
- Public repository: https://github.com/amanubhi/american-affordability-index
- Workflow: `.github/workflows/pages.yml` publishes the checked-in browser companion in `web/dist` on every push to `main`.
- Implementation: browser-only companion. Streamlit is separately runnable from app.py.
- Earlier versions of the dashboard were published on a third-party sites host. That host is retired; GitHub Pages is now the only public URL.

## GitHub release and CI

- Public repository: https://github.com/amanubhi/american-affordability-index
- Default branch: codex/initial-release
- Initial release commit: 84a6131492d9805af20affa60e00b1001deaabd5
- Clean-environment run: https://github.com/amanubhi/american-affordability-index/actions/runs/39312426715
- Result: succeeded. Dependency installation, full offline pipeline with storytelling, six JS cases, 24 Python tests and artifact upload all passed in 54 seconds.
- GitHub emitted nonblocking action-runtime/runner-migration annotations. They did not prevent the validated build.
- The follow-up documentation/chart-label correction is validated by the subsequent commit's workflow.

No Streamlit server is hosted on GitHub Pages. The public deployment is the generated browser-only companion. The four-page Streamlit app is tested and included in the repository for local or separate Community Cloud deployment. No paid hosting, scheduled refresh or LinkedIn posting was performed.
