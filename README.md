# Dependabot workaround for use in templates

- Setup a fake workflow with all the actions that need an update
  - They can be pinned by a hash
- Get the hash when generating the workflow where you need to use it

```
#!/bin/bash
set -euo pipefail
# set -x

find_action_version() {
    local -r action="${1}"
    local -r workflow=".github/workflows/pages.yml"
    if [[ $(command -v yq) ]]; then
        yq ".jobs.foo.steps[] | select(.name == \"${action}\")| .uses" < "${workflow}"
    else
        python3 -c 'import sys, yaml, json; y=yaml.safe_load(sys.stdin.read()); print(json.dumps(y))' \
            < ${workflow} \
            | jq -r ".jobs.foo.steps[] | select(.name == \"${action}\")| .uses"
    fi
}

main() {
    # Get action versions
    declare -A actions
    actions["actions/checkout"]="$(find_action_version "actions/checkout")"
}

main "${@}"
```
