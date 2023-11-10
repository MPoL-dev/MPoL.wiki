To release a new version of MPoL, follow these steps in order:

- Ensure all tests are passing on your PR
    * If tests are passing locally and failing in the GitHub Actions workflows, compare the code dependencies in `setup.py` with your local versions
- Ensure the docs build locally without errors or warnings

- Update the code version in `__init__`
- Update the version history in `changelog.md`

- Update the contributors in `CONTRIBUTORS.md`
- Update the citation and copyright year in `README.md`

- Merge your PR into `main` 

- Publish a pre-release 
    * Ensure the `pre-release.yml` workflow passes 

- Publish a (true) release, which will be automatically uploaded to PyPI and archived on Zenodo 
    * Verify this by ensuring the `package.yml` workflow passes