# Cross-modal alignment: code and results

Experiment code, recorded results and offline reproducibility checks.

```sh
python -m pip install -r requirements.txt
python -B verify_release.py
```

Python 3.12; the check validates hashes and replays eight recorded result groups
without training or model loading. See each group README for its scope.

Version **v3.9** adds [peer voting in visual question answering](replay/peer-vote-replay.zip).
Extract it separately and run `python -B Replay.py` in the extracted directory.
The grouped replay uses Python 3.10+ and the standard library.
See the [source credits](Release%20Notes%20v3.9.md) and the bundled README.

Version **v3.8** adds a [fixed-panel scoring example](replay/fixed-panel-scoring-example.zip) with scoring code and synthetic inputs.

Version **v3.7** adds an [aggregate retrieval replay bundle](replay/retrieval-evaluation-replay.zip).
Extract the bundle and follow its README. It does not reproduce original model
inference or paired bootstrap intervals from aggregate counts alone.

Version **v3.6** adds a [CPU scalar replay bundle](replay/flickr30k-scalar-replay.zip).
Extract the ZIP into an empty directory, install its pinned NumPy and run
`python -I -B review.py` there. No inference or training is performed.

Version **v3.5.1** adds versioned project state assets and CPU restoration support.
See `state_access/ACCESS.md` for download, verification and restoration commands.
States are separate release assets; source datasets and foundation weights are
not supplied. Manuscript and editorial materials are not distributed.

`MANIFEST.json` binds repository files; `state_access/StateIndex.json` binds the
state shards and logical mapping. Earlier tags and releases remain unchanged.
MIT applies only to named project software in `LICENSE_SCOPE.json`; data and
checkpoints retain separate terms. See `LICENSE_SCOPE.md` and the state notice.
