# devops-security-skills

Practical DevOps security review skills: CI pipelines, secrets, containers, and infrastructure as code. Written from hands-on practice; honest scope, no inflated claims.

## Skills

| Skill | What it covers |
|---|---|
| [ci-pipeline-injection](skills/ci-pipeline-injection/SKILL.md) | Find untrusted input reaching shell steps in CI workflows. |
| [secret-scanning-triage](skills/secret-scanning-triage/SKILL.md) | Triage leaked-secret findings without crying wolf or missing real keys. |
| [container-image-hardening](skills/container-image-hardening/SKILL.md) | Review container images for attack surface you can actually remove. |
| [iac-misconfiguration-review](skills/iac-misconfiguration-review/SKILL.md) | Catch infrastructure-as-code mistakes before they become public buckets. |
| [dependency-supply-chain](skills/dependency-supply-chain/SKILL.md) | Reduce the risk that a dependency update becomes your incident. |
| [kubernetes-rbac-audit](skills/kubernetes-rbac-audit/SKILL.md) | Audit who can do what in a cluster, including service accounts. |
| [artifact-signing-verification](skills/artifact-signing-verification/SKILL.md) | Make sure what you deploy is what you built. |
| [backup-restore-drills](skills/backup-restore-drills/SKILL.md) | Prove backups work by restoring them, not by trusting green checkmarks. |
| [incident-access-breakglass](skills/incident-access-breakglass/SKILL.md) | Design emergency access that is fast in a crisis and auditable after. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Authorized testing only. Work in your own accounts and staging environments; never probe infrastructure you do not own or have written permission to test.

## License

MIT. See [LICENSE](LICENSE).
