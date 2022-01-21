# Before the release
- [ ] Local compatibility test with ttk-dev

- [ ] Update ttk-dev/paraview/patch for the new version

- [ ] Dump the source in the repository (new branch)

- [ ] Apply ttk-dev/paraview/patch and commit

- [ ] Add the tag "vx.y.z" (where x.y.z is ParaView's version)

- [ ] Make the new branch the default branch

- [ ] Generate headless packages for the ttk's CI (add tag "v5.10.0-headless")

- [ ] Update ttk's CI to use the latest headless packages (.github/workflows/: cacche.yml, check.yml, test.yml)

# After the release

- [ ] Test the package in a ubuntu virtual box

- [ ] Modify the asset URL in ttk packaging

- [ ] Update https://topology-tool-kit.github.io/installation.html

