# AI-Fi Command Center

The Command Center is the administration role in AI-Fi’s historical eight-node reconstruction plan. The guide assigns it the job of mapping nodes and checking their connectivity.

[Read the cluster reconstruction guide](RECONSTRUCTION.md)

| Question | Where to look |
| --- | --- |
| Which repositories covered the cluster? | The **Repositories** table identifies eight named roles. |
| What was the operator expected to restore? | **Set Up Command Center** and **Verify Connectivity** describe the host inventory and verification script. |
| Which materials are available here? | The tracked archive supplies the guide. The referenced host inventory and connectivity script are external prerequisites. |

### Inspect the archive

Run this command in a clone to list the tracked guide and the two operator artifacts it references. In the documented revision, only the guide appears.

```sh
git ls-files -- RECONSTRUCTION.md CLUSTER_ACCESS.md verify_all.py
```

This archive supports review of the original topology. Live host state and restore results require separate operational evidence.
