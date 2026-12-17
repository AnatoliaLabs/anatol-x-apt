# Anatol-X APT Repository

The official package repository for the Anatol-X Linux distribution—updates for the Anatolium web browser and Anatol-X applications are automatically delivered to users from here.

- **Usage (on Anatol-X systems):** Connects to `https://anatolialabs.github.io/anatol-x-apt`
via `/etc/apt/sources.list.d/anatol-x.sources`. 
Signature verification is mandatory (`Signed-By`).
- **Publishing (for repository maintainers):**
```bash
sudo apt-get install -y reprepro   # Debian/Ubuntu
sudo dnf install -y reprepro dpkg  # Fedora
scripts/add-package.sh /path/to/package_1.0.0_amd64.deb
git commit -m "Package: anatolium 0.4.1" && git push
```
GitHub Pages publishes the updates within a few minutes.
- **Structure:** `dists/` (signed `InRelease` + indices), `pool/` (package files),
`conf/distributions` (reprepro configuration), `scripts/add-package.sh` (utility script).
- **Signing Key:** `5C4945D31E22475E` — *Anatolium RPM Signing* (Anatolia Labs). 
The public key is stored in this repository as `pubkey.asc`. **The private key is never included in this repository.**
- **Cost:** 0 TL. (GitHub provides free hosting; soft limits: 1 GB site size,
approximately 100 GB/month bandwidth. In case of exceeding these, migration to Cloudflare R2 is also 0 TL.)
- **Versions:** Only the last 2 versions are kept within `pool/`. Old ones are deleted.

If you need a secret key (for publishing): If you are a member of Anatolia Labs,
consult with the founder. The exported key should not be pasted into a chat or repository;
instead, the output of `gpg --armor --export-secret-keys` should be added directly
to the relevant Actions secret or a secure vault.
