# Felucca reference builds

These files are local development references in `research/felucca-releases/`.
The published source archives and checked binaries identify the baseline for
PatchTide's first clean build. The first PatchTide task is to reproduce
Felucca SMK with the pinned toolchain and record the linker map and memory
usage. See the [project plan](plan.md#first-build-and-milestones).

## Published releases

| Target | Publisher release | Source revision | Reference |
| --- | --- | --- | --- |
| FM-1 | [Felucca 1.8.3](https://github.com/hugelton/Felucca/releases/tag/v1.8.3) | `389ab2b6a846121fef64dbff28dd05357e82aa52` | Publisher's complete `.fwsc` and matching source archive |
| SMK-37 Pro and Elite | [Felucca SMK 0.9.30 Beta](https://github.com/ChanceTheMaker/felucca-smk/releases) | `9423e811ce452bd6adc38a5a0faed5f98cd29a58` | Publisher's app binary, matching source archive, and `public-release.json` |

The SMK release integrates Felucca 1.6.1 at
`a53ecf428c29c780108fd70a31b71a32a6b5c313`. Its author validated the app on
Pro and records the remaining Elite and final-build checks in the release
manifest. [Felucca SMK installer](https://chancethemaker.github.io/felucca-smk/)

## Checked local files

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `felucca-1.8.3.fwsc` | 610286 | `49af224db01eb1132b1f80b68788b62d949a8d2dae3b0ce10838c50bd43e34ec` |
| `felucca-1.8.3-source.tar.gz` | 5998480 | `c88addf5c0a49679d4adae4881c9082cdee815cbddca7fe0d617a2109797ea82` |
| `felucca-smk-0.9.30-app.bin` | 429376 | `e8ff418cb1eba18b92dd43b22eca08d8bd6e1e5165596c2775c08d749cf5b488` |
| `felucca-smk-0.9.30-source.zip` | 13308072 | `a65057cec057f12719df8fb349030323e75b782ab762b982c4b666703d3f1a48` |
| `public-release.json` | 1348 | `67c1798803ec1fb069e0dd262f9cb744bcffd68fb4240d7b13f2749a821ce602` |
| `felucca-smk-0.9.30-pro-from-016.fwsc` | 705252 | `6a4f79b40f85702307dc42f3de5671e1c9af7520e395fd55d9f7590683fbe9c5` |
| `felucca-smk-0.9.30-elite-from-016.fwsc` | 705236 | `ef8aaa3225494d65a1e89a116fc2f1a51fb9fbfc0b301d0391c1cc3d42f9321a` |

The first five SHA-256 digests match the publishers' release records. The
last two files were generated offline using `buildSmkPublicPackage` in
`web/smk37-package.js` from the matching publisher source archive. For each
target, use its official 016 package, the released app, and the released
manifest. Save the returned `factory` bytes for the model-specific `.fwsc`.
The packager checks the stock digest and app region before assembling the
package. The official inputs are available from the existing M-VAVE kit.
[Official M-VAVE SMK37 OPEN workbench](https://open.m-vave.com/smk37-workbench)

| Official 016 input | SHA-256 |
| --- | --- |
| `SMK37-Pro-V16.fwsc` | `2d98ce72530e71d617384963423820536f094501299e2cfec0a8d3c3fb6bcfb0` |
| `SMK37-Elite-V16.fwsc` | `b2ee38abfef3ae922e4eecdb8a551e14345300ae6f270265feacd33b6ef99cb6` |

Two runs produced identical bytes for each SMK model. The Hub's independent
FWSC parser checked payload CRCs and identified the three packages as
`FM-1_918` (20 blocks), `SMK-37 Pro_930` (36 blocks), and
`SMK-37 Elite_930` (20 blocks). These are offline checks. Keep the generated
SMK packages under ignored `research/` because they contain vendor data. Follow
the [device safety rules](../AGENTS.md#device-safety-and-audio) for physical testing.
