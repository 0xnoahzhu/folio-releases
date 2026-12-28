# License

Folio is free to download and use. Its source code is not public, except
Folio's ledger engine, which is GPL-2.0 (see below).

© 2026 Noah Zhu. All rights reserved.

## Folio and the GPL

Folio is built on [Beancount](https://github.com/beancount/beancount), which is
licensed under the GNU GPL version 2. Folio follows it like this:

- **Folio's ledger engine is GPL-2.0.** The engine is the small Python program
  inside Folio.app that loads, checks and queries your ledger. It uses
  Beancount directly (in the same process), so it counts as a work based on
  Beancount and is under the same license. Its source code ships inside
  Folio.app as readable Python files, in `Folio.app/Contents/Resources/engine/`.
- **The rest of Folio is a separate program.** The app you see (its window,
  Filio, privacy masking, sync) runs in its own process. It starts the engine,
  git and the other tools as separate programs and talks to them through
  pipes, the way any app runs a command-line tool, or, for Fava, through a web
  address that exists only on your Mac. It contains no GPL code, so
  the GPL does not extend to it.
- **The tools are not in the app.** Folio downloads the ones you pick from
  their publishers: Beancount and Fava from [PyPI](https://pypi.org/), Python
  from [python-build-standalone](https://github.com/astral-sh/python-build-standalone/releases),
  and Git from [dugite-native](https://github.com/desktop/dugite-native/releases),
  the build GitHub Desktop uses. From Git it removes only parts it does not
  use, such as the Keychain helper and Git LFS. git-crypt, which has no Mac
  release of its own, comes from
  [folio-tools](https://github.com/0xnoahzhu/folio-tools/releases), with its
  source beside it.

You can get the complete source code of every GPL program that Folio
distributes by opening an issue in the
[folio-releases](https://github.com/0xnoahzhu/folio-releases/issues) repository:
the engine and git-crypt for any release, and also Git, Beancount, beanquery,
beanprice and the other GPL programs that were inside the app up to Folio
1.2.10. This offer is valid for at least three years after each release.

## Open-source software Folio uses

| Component | License | How Folio uses it | Source |
|---|---|---|---|
| Folio's ledger engine | GPL-2.0 | Separate program | Inside Folio.app |
| [Beancount](https://github.com/beancount/beancount), [beanquery](https://github.com/beancount/beanquery) | GPL-2.0 | Used by the engine | [PyPI](https://pypi.org/project/beancount/#files) |
| [beanprice](https://github.com/beancount/beanprice) | GPL-2.0 | Used by the engine | [PyPI](https://pypi.org/project/beanprice/#files) |
| [Fava](https://github.com/beancount/fava) | MIT | Separate program | [PyPI](https://pypi.org/project/fava/#files) |
| [Git](https://git-scm.com/) | GPL-2.0 | Separate program | [kernel.org](https://www.kernel.org/pub/software/scm/git/) |
| [git-crypt](https://www.agwa.name/projects/git-crypt/) | GPL-3.0 or later | Separate program | [agwa.name](https://www.agwa.name/projects/git-crypt/downloads/) |
| [Python](https://www.python.org/) | PSF-2.0 | Runs the engine | [python.org](https://www.python.org/downloads/source/) |
| [OpenSSL](https://www.openssl.org/) | Apache-2.0 | Inside git-crypt | [GitHub](https://github.com/openssl/openssl/releases) |
| [Sparkle](https://sparkle-project.org/) | MIT, with parts under BSD and similar licenses | Part of the app | [GitHub](https://github.com/sparkle-project/Sparkle) |
| [Figtree](https://github.com/erikdkennedy/figtree) and [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) fonts | OFL-1.1 | Part of the app | Their project pages |

The license texts of what is part of the app are in
`Folio.app/Contents/Resources`.

Each release pins the latest stable version of these tools. In the app,
**Settings → Tools** shows the version, license and source link of each
download: Ledger engine (Python with Beancount, beanquery and beanprice), Git,
git-crypt and Fava. The Ledger engine and Fava also bring the Python packages
they need, most under MIT, BSD or Apache-2.0;
[certifi](https://github.com/certifi/python-certifi) is MPL-2.0, and
[beangulp](https://github.com/beancount/beangulp), which comes with Fava, is
GPL-2.0. `tools.lock.json` in `Folio.app/Contents/Resources` lists every
package with its version and license.
