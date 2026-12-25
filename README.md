# Ferrosky plugin catalogue

The list of plugins that [Ferrosky](https://github.com/acocalypso/ferrosky) offers for installation.
The plugins live in the repositories of their authors; this repository only says where they are,
which key signs them and what their files contain.

## Add your plugin

1. Start from the [plugin template](https://github.com/acocalypso/ferrosky-plugin-template) and
   publish a release. Its files must be signed.
2. Download the packages of the release with their `.minisig` files and write the entry:

   ```sh
   ferrosky plugin catalog-entry --public-key <your public key> \
     --description "One line about the plugin." --category capture \
     --file plugins/<id>.toml *.zip *.tar.gz
   ```

3. Send the file as a pull request. For a new version, run the same command again with the new
   packages.

## Rules

- The plugin is open source and `LICENSE` is in the package.
- It does what its description says, and asks only for the permissions it needs.
- It does not collect data about users or their equipment without asking them.
- An id belongs to the repository that used it first. A published version never changes; publish a
  new version instead.
- Keep your private key safe. Without it, users cannot update your plugin.

The checks download every new package and compare it with the entry. Every entry is reviewed and
merged by the maintainer. **The catalogue says who a plugin comes from and that nobody changed it on
the way. It does not promise that the plugin is free of faults.** A plugin runs as a program on the
user's computer.

A plugin that breaks these rules is withdrawn: its releases are removed from the entry. The file stays, so
that nobody else can take the id. Installed copies keep working, but get no updates.

## Use another catalogue

Ferrosky can use any catalogue made this way, for example inside a club:

```toml
[plugins]
catalogUrl = "https://example.org/plugins/index.json"
catalogKey = "<public key that signs the index>"
```
