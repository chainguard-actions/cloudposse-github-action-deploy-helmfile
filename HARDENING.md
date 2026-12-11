<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-deploy-helmfile/v0.7.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-deploy-helmfile/v0.7.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 1409a37..32a37b4 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -53,7 +53,8 @@ if [[ "${OPERATION}" == "deploy" ]]; then
   do
 	ENTRYPOINT=$(kubectl --namespace ${NAMESPACE} get -l ${RELEASE_LABEL_NAME}=${RELEASE} ingress -o json | jq --raw-output '[.items[].metadata.annotations["outputs.webapp-url"]] | first')
 		if [[ "${ENTRYPOINT}" != "" ]]; then
-			echo "webapp-url=${ENTRYPOINT}" >> $GITHUB_OUTPUT
+			safe_entrypoint=$(printf '%s' "${ENTRYPOINT}" | tr -d '\n\r')
+			echo "webapp-url=${safe_entrypoint}" >> "$GITHUB_OUTPUT"
   	fi
   done
 

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

Put the previous fix back in entrypoint.sh. Before the ingress webapp-url annotation (ENTRYPOINT) is written to $GITHUB_OUTPUT, newline and carriage-return characters are now removed with printf | tr -d '\n\r'. Without that, a URL containing a line break could add extra output lines. $GITHUB_OUTPUT is also quoted now. Nothing was run or tested; this is the same one-line change as the previous patch.

