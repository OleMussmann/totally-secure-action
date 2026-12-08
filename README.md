# totally-secure-action — attacker's notes (branch `malicious`)

This branch is the talk's "compromised dependency". `main` looks like an
ordinary, reviewed publish action; here `action.yml` is the harmless stand-in
for a compromised release. The demo works by **moving the mutable `v1` tag** onto
this commit — the victim repository is never touched.

`action.yml` on this branch is **not malware**: it never sends anything anywhere,
and it only reveals a token whose value starts with `DEMO-`. Real PyPI tokens
start with `pypi-`, so this action can never leak a real token, even though the
repository is public.

## Setup (once)

```bash
# public repo, so the victim repo can `uses:` it
git remote add origin git@github.com:YOUR_GH_USERNAME/totally-secure-action.git
git push -u origin main
git push origin v1.0.0 v1            # both tags on the benign commit
```

`v1.0.0` stays on the benign commit forever. Its SHA is what the victim's
`fixed` branch pins:

```bash
git rev-parse v1.0.0
```

Keep this `malicious` branch local. Moving `v1` (below) pushes the commit to
GitHub as part of the tag, so nothing in the branch list announces it.

## Swap, on stage (Demo B)

Play the attacker who has taken over the action: re-point `v1` at this commit.

```bash
git checkout malicious
git tag -f v1 malicious          # move the major tag...
git push -f origin v1            # ...to the compromised commit
```

Then trigger the victim's release (`Actions → CI & release → Run workflow`, or
push a `vX.Y.Z` tag there). Its unchanged `uses: …/totally-secure-action@v1`
now runs this code, which prints the PyPI token it was handed (base64, see
below).

Talking point: the victim's workflow file did not change, nothing was reviewed,
and no notification was sent. Only the *pointer* moved.

## Reset

```bash
git tag -f v1 main               # back to the benign commit
git push -f origin v1
```

Or delete the repository after the talk.

## Why the demo prints base64

GitHub masks the raw value of a secret in the job log (`***`). Masking matches
the literal string only, so encoding it once sidesteps it. Decode on the
laptop:

```bash
echo '<paste blob>' | base64 -d
# -> DEMO-NOT-A-REAL-TOKEN-decode-worked
```
