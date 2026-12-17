# openmodels model store

> **Preview:** `openmodels-hub` isn't on PyPI yet, so the commands below won't work until its first release.

A model store is a GitHub repository of [openmodels](https://github.com/openmodels-dev/openmodels) files and
the catalog that describes them. Anyone who can read the repository can pull its models, checked against the
catalog before they're used:

```bash
pip install openmodels-hub
openmodels pull gh:<owner>/<repo>/example-pls
```

openmodels files hold no code, so a model from a store is read as data and can't run anything when you load it.

## Start a store from this template

1. Click **Use this template** on GitHub and create your repository (public, or private for your team).
2. In `store.toml`, set the store's `name`, `description` and `[owner]`.
3. Replace the example model with your own (below), or keep it while you try things out.
4. Build the catalog and commit it:

   ```bash
   pip install openmodels-hub
   openmodels store index
   git add . && git commit -m "Add my models"
   ```

## Layout

```text
store.toml                       # you write this: the store and each model's description and license
openmodels-store.json            # `openmodels store index` writes this; don't edit it by hand
models/
└── example-pls/                 # the model's name
    └── 1.0.0/model.json         # one file per version
```

## Add a model

Save it with openmodels 0.4 or later into `models/<name>/<version>/`:

```python
from openmodels import SerializationManager, SklearnSerializer

SerializationManager(SklearnSerializer()).save(
    model,
    "models/my-model/1.0.0/model.json",
    canonical=True,             # the same model always gives the same file: readable git diffs
    feature_names=wavenumbers,  # optional: the names of the input columns
    verify=X_check[:5],         # optional: rows stored in the file and rerun on load
)
```

Then add a `[models.my-model]` table to `store.toml` with a `description` and a `license`, and run
`openmodels store index` again. JSON, YAML and msgpack files are accepted; pickle files are refused.

Verification rows are stored in the file, so anyone who can read the store can read them. Use rows you may
publish, or leave them out.

Large files are better published as release assets than committed: upload the file to a GitHub release and list
it under `[[models.<name>.assets]]` in `store.toml`. See
[Publishing a store](https://openmodels-dev.github.io/openmodels-hub/publishing.html).

## Pull from the store

```bash
openmodels pull gh:<owner>/<repo>/example-pls          # the latest version
openmodels pull gh:<owner>/<repo>/example-pls@1.0.0    # a given version
```

For a private store, readers need a GitHub token that can read the repository: `gh auth login`, or a
fine-grained token with read-only access to its contents in `GITHUB_TOKEN`. In an organization that uses SSO,
the token must be authorized for it. See
[Using stores](https://openmodels-dev.github.io/openmodels-hub/using-stores.html).

## You are responsible for

- the license of each model, declared in `store.toml`;
- what the files contain, verification rows included;
- who can read the repository, if it is private.
