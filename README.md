# test-drupal12 for DDEV testing only

This is the Drupal 12 fixture for `TestDdevFullSiteSetup` in [ddev/ddev](https://github.com/ddev/ddev) (`pkg/ddevapp/ddevapp_test.go`, the `TestPkgDrupal12` entry). The code, including `vendor/`, is committed so the test can run from the release tarball; the database and files are release assets.

It was built with the [DDEV Drupal 12 quickstart](https://docs.ddev.com/en/stable/users/quickstart/#drupal-drupal-12) and the Umami demo profile. Drush 15 dropped `site:install`, so it uses Drush 14 (`drush/drush:^14@dev`, with `minimum-stability: dev` and `prefer-stable: true` keeping everything else stable). The Drupal 12 project template has no `require-dev`, so nothing dev-only ends up in `vendor/`.

## Update to the latest Drupal 12 (usual case)

```bash
ddev config --auto
ddev start
ddev composer update -W
```

Then rebuild the database and files below.

## Rebuild the codebase from scratch

Only needed if the project template changes (for example for Drupal 13). `ddev composer create-project` needs a nearly empty project; it skips `.ddev`, `.git`, `.tarballs`, `.idea` and `.vscode`.

```bash
mv README.md .gitignore ~/tmp/
rm -rf composer.json composer.lock vendor web recipes LICENSE.txt .editorconfig .gitattributes .DS_Store
ddev composer create-project "drupal/recommended-project:^12"
ddev composer config minimum-stability dev
ddev composer require "drush/drush:^14@dev" -W
mv ~/tmp/README.md ~/tmp/.gitignore .
```

## Rebuild the database and files

`COPYFILE_DISABLE=1` and `--no-xattrs` keep macOS metadata, such as `._db.sql`, out of the tarballs. They change nothing on Linux.

```bash
ddev drush site:install demo_umami --account-name=admin --account-pass=admin -y
# The test expects this title on /recipes/super-easy-vegetarian-pasta-bake
ddev drush php:eval '$n = \Drupal\node\Entity\Node::load(3); $n->setTitle("Super easy vegetarian pasta bake TEST PROJECT"); $n->save();'
ddev export-db --file=.tarballs/db.sql --gzip=false
COPYFILE_DISABLE=1 tar --no-xattrs -czf .tarballs/db.sql.tar.gz -C .tarballs db.sql
cp .tarballs/Logo.png web/sites/default/files/
COPYFILE_DISABLE=1 tar --no-xattrs -czf .tarballs/files.tgz -C web/sites/default/files/ .
```

## Publish

- `git add -A` (`.tarballs/db.sql*` and `files.tgz` are not committed), commit and push.
- Create a release whose tag is the Drupal version (for example `12.0.1`), with `.tarballs/db.sql.tar.gz` and `.tarballs/files.tgz` as assets.
- Update the `TestPkgDrupal12` URLs and `ArchiveInternalExtractionPath` in `ddev/ddev` `pkg/ddevapp/ddevapp_test.go` for the new tag.
- Run the test there: `GOTEST_SHORT=22 make testpkg TESTARGS="-run TestDdevFullSiteSetup"`
