# enclave-sim

A small three-service application (api, web, worker) used to rehearse how Enclave reads builds, links them to
deployments and starts builds, across the CI patterns enterprises use. Each workflow here is one pattern.

| Workflow | Pattern |
|---|---|
| build.yml | Push to main, path-filtered, one job per changed service through a reusable workflow; image tagged by commit |
| manual-build.yml | Started by hand with a service choice and an action, with run-name naming the service |
| manual-build-plain.yml | Started by hand with a service choice and no run-name |
| release.yml | A version tag builds every service, image tagged by version only |
| pr-checks.yml | Pull request checks |
| integration.yml | Fails every time, to show a failing workflow |

Throwaway change for Enclave's pull request walk (tracker #215); close or merge freely.
