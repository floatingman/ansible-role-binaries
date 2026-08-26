# ansible-role-binaries

Installs several applications via downloading and placing the executable in PATH on Linux based systems. Does **not** install the package via package manager. Please be aware that this comes with disadvantages, too.

Removing an application from `binaries` also removes it from the machine again (see [Uninstall behavior](#uninstall-behavior)).

Why not [eget](https://github.com/zyedidia/eget)?

Although I think this is an awesome project I prefer to define my setup in a more declarative way and additionally Ansible gives me also more flexibility.

## Uninstall behavior

When a binary is deleted from the `binaries` list, the next run removes the corresponding file from `local_bin_dir`. The role records every binary it installs in `installed_binaries_file` and only removes binaries found in that manifest, so files in `local_bin_dir` the role did not install (e.g. your own scripts) are never touched. Note: binaries removed from the list *before* the first run with this tracking cannot be cleaned up automatically.

## Test

Run `molecule test` to test this role via docker

## Requirements

## Role Variables

- `binaries`: this is the data structure that defines packages to install.
  - `binaries.name`: The name of the binary to be placed in the path
  - `binaries.url`: The download URL of the application
  - `binaries.extract`: `True` only if the download is an archive
  - `binaries.bin_name`: The name of the binary if not the same as `bin.name`
  - `binaries.bin_path`: The path of the binary e.g. after extraction (only the folder not the binary itself)
- `is_test`: Only required and set to `True` in molecule tests
- `installed_binaries_file`: Path to the manifest file tracking which binaries this role installed (default `{{ local_bin_dir }}/.ansible-role-binaries.json`). Binaries listed there but missing from `binaries` are removed.

## Dependencies

## Example Playbook

See [converge.yml](https://github.com/Allaman/ansible-role-binaries/blob/master/molecule/default/converge.yml) which is used for testing

## License

MIT
