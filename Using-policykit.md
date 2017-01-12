# Add a policykit file

## With git
```
git clone https://github.com/franglais125/apt-update-indicator`
cd apt-update-indicator/
make install-policy
```
## Manually
- Copy this file https://raw.githubusercontent.com/franglais125/apt-update-indicator/master/policy/org.gnome.shell.extensions.apt-update-indicator.policy to /usr/share/polkit-1/actions/

# Extension setting
- You also need to go to the Advanced settings and check the corresponding option.
- By default, the command given works with the information provided in this wiki. If different filenames/paths are used, the command in the settings needs to be tweaked accordingly.