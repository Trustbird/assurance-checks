# Example report: Post-quantum readiness

**Synthetic example.** The repository, paths and evidence below are invented. No system was tested.

**Scope:** fictional appointment app, tracked source only. Production keys, deployments and traffic were not examined.

**First actions:** Ask the platform owner to establish which TLS group is negotiated at each hop. Ask the application owner to rehearse recovery from a matching backup of ciphertext and keys using synthetic data.

| ID | Status / priority | Evidence and impact | Recommended update | Verification and rollback |
| --- | --- | --- | --- | --- |
| PQ-01 | TLS declared; negotiated groups unknown. Unranked pending data lifetime and runtime evidence. | `deploy/proxy.example.conf:11–20` declares two HTTPS hops. This says nothing about either deployed key exchange. | Platform owner: document both hops and evaluate a vendor-supported hybrid key exchange on each, after confirming client compatibility. | Separately approved staging capture of the negotiated group per hop. Keep the prior tested configuration and document restoration. |
| PQ-02 | Encryption call confirmed in source; recovery unknown. High if the records cannot be recreated. | `app/records/storage.py:34–48` calls envelope encryption. No matching recovery procedure was found in the scoped files. | Application owner: document key versions, backup pairing, access approvals and restore ownership. Do not change the cipher based on this finding. | Restore synthetic ciphertext with the correct key version and show that a wrong key fails safely. Retain the old key and compatible reader until restoration is proven. |

**Not a finding:** An RSA public key in a unit-test fixture with no production caller is not evidence that production depends on RSA.

**Limitations:** No runtime TLS proof, provider configuration, or restore evidence was available. This is not a compliance determination.
