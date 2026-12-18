# DEDAENA project instructions

Follow the [DEDAENA capability adoption policy](https://github.com/zviadadzetornike-ops/dedaena-gateway-orchestration/blob/175a08f76e02f113f6d6c974bb2d3068053922f0/docs/capability-adoption.md). At intake, look for relevant capabilities in the current runtime and upstream documentation. Evaluate changes against this project's existing behavior before adopting them. Record verified results and unresolved dependencies in the central registry.

## Chat Gateway acceptance

Exercise both Z.ai streaming formats, fallback, cancellation and retry. Verify an authorized decision before the first provider request and response chunk. Denial and Gateway failure must produce zero provider requests.

Keep this route open in the central registry until the production Gateway contract and deployment evidence are verified. Capture the tested revision, deployment and Gateway audit identifier with the acceptance evidence.
