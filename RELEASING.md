# Releasing

This project publishes distributions to PyPI from a GitHub Release using PyPI
Trusted Publishing. The release workflow uses OIDC and does not require a
stored PyPI credential.

## One-Time Maintainer Setup

Before the first release, a maintainer with access to the PyPI project must
register this repository as a trusted publisher on PyPI.

Use these values:

- PyPI project: `tsugi-kpool`
- GitHub owner: `tsugiai`
- GitHub repository: `tsugi-kpool`
- Workflow filename: `release.yml`
- GitHub environment: `pypi`

If the PyPI project does not exist yet, create it through the first trusted
publishing release flow or reserve it using the maintainer account before
publishing.

## Release Steps

1. Confirm that `pyproject.toml` has the intended version.
2. Create and publish a GitHub Release in `tsugiai/tsugi-kpool` using a tag that
   matches the version, for example `v0.1.0`.
3. The `Release` workflow builds the source distribution and wheel with
   `python -m build`.
4. The workflow publishes the contents of `dist/` to PyPI through OIDC Trusted
   Publishing.
5. Verify the package page at `https://pypi.org/project/tsugi-kpool/` after the
   workflow completes.

The workflow runs only when a GitHub Release is published. It is not intended to
publish on every push, pull request, or manually dispatched run.
