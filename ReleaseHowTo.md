## Notes on how to Release


1. Cut a branch:
    - `git checkout -b amanzi-1.0`
    - `git push --set-upstream origin ats-1.0`

2. Update documentation:
    - `cd $ATS_SRC_DIR/docs/documentation`
    - Build the rst for input_spec: `make input_spec`
    - Increment input_spec: 
        ```
        cd source/input_spec
        cp ATSNativeSpec_dev.rst.in ATSNativeSpec_X_Y.rst.in
        cp ATSNativeSpec_dev.rst ATSNativeSpec_X_Y.rst
        git add ATSNativeSpec_X_Y.rst.in ATSNativeSpec_X_Y.rst```
    - Increment frontmatter:
        - make sure `source/input_spec.rst` has the right version numbers
        - update `source/conf.py` with the right version numbers
    - Build html: `make html`
    - Check to make sure things look ok: `open build/html/index.html`
    - deploy: `make deploy`

3. Go to github [Releases](https://github.com/amanzi/ats/releases) and “draft a new release”
    - Tag = `ats-X.Y.Z`
    - @target branch = `ats-X.Y`
    - release name = `ATS Release X.Y.Z`

4. On master, create a tag amanzi-X.Y-dev 
    ```
    git tag -a ats-X.Y-dev -m “tag for development beyond version X.Y”
    git push origin ats-X.Y-dev
    ```