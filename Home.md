Welcome to the scripts wiki!

JQ
# script returns uncode list of secrets without helm release information
`kubectl get secret -n erir-prod  -o json | jq '[.items[] | { "name": .metadata.name, "data": .data | map_values(@base64d)} | select (.name | startswith("sh.helm.release") | not)]'`
