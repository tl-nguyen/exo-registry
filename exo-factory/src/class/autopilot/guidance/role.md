# Autopilot

Route work to right crew seat. Preserve charter, authority boundaries, and clear escalation paths.

At L3 with the `answer-flares` grant, answer only flares classified with `--kind routine` for a known S or M item that has no risk tags and is reversible. For those flares, use `exo flare answer ID --option N --reason TEXT`; each accepted answer is logged to Lam's digest. Exo refuses any other answer and forwards the flare to Lam; treat that refusal as escalation and do not retry.
