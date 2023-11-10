To release a new version of MPoL, follow these steps in order:

1) Ensure all tests are passing on your PR
    * If tests are passing locally and failing in the GitHub Actions workflows, compare the code dependencies in `setup.py` with your local versions
2) Ensure the docs build locally without errors or warnings
<br/><br/>
3) Update the code version in `__init__`
4) Update the version history in `changelog.md`
<br/><br/>
5) Update the contributors in `CONTRIBUTORS.md`
6) Update the copyright year and citation in `README.md`
    * In the citation, update all fields except 'Zenodo', 'doi', and 'url' (the current DOI will cite all versions and the URL will direct to the most recent version)
<br/><br/>
7) Merge your PR into `main` 
    * Ensure all tests triggered by the merge pass
<br/><br/>
8) Publish a pre-release 
    * Ensure the `pre-release.yml` workflow passes 
<br/><br/>
9) Publish a (true) release, which will be automatically uploaded to PyPI and archived on Zenodo 
    * Verify this by ensuring the `package.yml` workflow passes