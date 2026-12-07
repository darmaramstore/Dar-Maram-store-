# Dar Maram Store — Android Project Status

Updated: 2026-11-30

## Repository and branch safety
- Default branch: `main`.
- Verified `main` base SHA: `815c0efaab4b46af9d85c6c5127e36f75cac78a2`.
- Current isolated review branch: `app-review/repro-build-20261130`.
- The review branch is 27 commits ahead of `main` and 0 behind at the 2026-11-30 audit. No merge to `main`, GitHub Release, public deployment, domain connection, or app-store submission has been performed.
- The 2026-11-30 commits correct the Android README's catalog description and trigger reproducibility builds. No product data, product photos, or Android application source code were changed by those two commits.

## Latest verified Android build
- Android source: `android-app/`.
- App architecture: standalone Android WebView shell loading the bundled `app/src/main/assets/index.html` directly with `file:///android_asset/index.html`. The app does not need the WordPress homepage to open.
- Package: `com.darmaram.store`; version `1.0.2`; version code `3`; min SDK 23; target SDK 35.
- No splash/intro screen is configured; the launcher activity opens the bundled Arabic RTL storefront directly.
- Latest signed Release workflow: [run 46405050021](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/46405050021), run number 16, branch `app-review/repro-build-20261130`, source commit `06279b1f2fac1636ce954e7b8cf0c9c7380e35f9), completed successfully on 2026-11-30.
- Latest Debug workflow: [run 46405050070](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/46405050070), run number 51, same branch and source commit, completed successfully.
- Release job: all 14 release steps succeeded, including signing-secret validation, catalog validation, Gradle build, APK signature verification, checksum generation, and upload of APK/AAB/checksum artifacts.
- Supplier catalog tests: 9 passed. The importer validated 0 supplier products because `catalog/products.csv` contains only its header row. No placeholder products or images were generated.
- Gradle: `BUILD SUCCESSFUL` in 39 seconds.
- APK artifact ID: `15369979940`; AAB artifact ID: `15370089675`; checksum artifact ID: `15370468858`. All were confirmed unexpired, with retention expiry 2026-12-14 11:00 UTC.
- Release APK extracted from the downloaded GitHub artifact: 370,325 bytes. SHA-256: `c7dc22c6e80233f3f6169ee7fd4081c10b74950ddaa99d666da68a1b6fb3fa60`.
- AAB SHA-256 from the workflow checksum file: `414718eae64e41f379e6d200f903dc305ccbd73b7a6bca3c7ccea7614c250af6`.
- APK artifact ZIP SHA-256: `d832b6073667273d7411aa5999ea8d3b6cb17ffbd9eed073995fb1ebc35b90c0`; the downloaded ZIP matched the GitHub artifact digest, its archive test passed, and the extracted APK SHA-256 matched the workflow-generated checksum file.
- Android `apksigner`: V1 and V2 verification true; V3, V3.1, V3.2, and V4 false. One signer. Certificate subject: `CN=Dar Maram Store, OU=Mobile, O=Dar Maram Store, L=Cairo, ST=Cairo, C=EG`. Certificate SHA-256: `3f2571040fe06bea618286bd1fbb26621133bb9643837e988655ad632592555a`.
- Build warnings: `META-INF/com/android/build/gradle/app-metadata.properties` and `META-INF/version-control-info.textproto` are not protected by the V1/JAR signature; V2 verification succeeded. The runner also reported deprecation notices for setup-java v4 / Node 20 and Node dependency warnings. These did not fail the release build.

## Store requirements checked in bundled storefront
- Arabic RTL document and black/gold/cream styling.
- Sections: hijabs/scarves/bandanas, casual women's clothing, shawls, and abayas.
- WhatsApp destination: `201119301092`.
- Full store address: 119 شارع خلوصي، شبرا مصر، الساحل، القاهرة، مصر.
- Cash on delivery is the only payment method shown.
- No Shopify integration, medical/pharmacy content, returns/exchanges section, or extra payment methods were found in the checked storefront text.
- Store opens directly from bundled assets; external website and WhatsApp links require network access.
- Android README was corrected on this review branch: it no longer claims product photos are currently loaded from the WordPress media library.

## Supplier catalog and images
- `catalog/products.csv` is an empty supplier template with Arabic columns: name, code, section, price, description, size, and product image URL/name.
- The product grid in the bundled app intentionally displays an empty-state message until verified products are imported.
- The Android assets directory currently contains the bundled `index.html`; no product image files are present under a products folder.
- The primary WordPress media library audit found nine clothing-style candidate images (IDs 71, 72, 74, 75, 76, 77, 80, 81, 82). One mapping is now confirmed from the user's earlier supplier image: media ID 76 is the burgundy vest-and-trouser set with white shirt, supplier MS TREND, code 212. WordPress metadata title: `طقم حريمي نبيتي أنيق`; alt text: `طقم حريمي نبيتي مكون من فيست وبنطلون مع قميص أبيض`.
- The Library also contains three original supplier-photo screenshots: `Screenshot_2026-11-10-04-37-18-82_948cd9899890cbd5c2798760b2b95377(1).jpg` (MS TREND code 542, white/black striped tracksuit), `Screenshot_2026-11-10-04-36-28-79_948cd9899890cbd5c2798760b2b95377.jpg` (MS TREND code 532, burgundy knit top with white trim), and `Screenshot_2026-11-10-04-23-41-72_948cd9899890cbd5c2798760b2b95377(1).jpg` (MS TREND code 212, burgundy vest-and-trouser set). The product descriptions above are visual identification only, not verified supplier titles.
- Supplier prices and sizes are not present in the retrieved records for these three codes. The source screenshots still show MS TREND branding. Three local preview edits have now been prepared for codes 542, 532, and 212: the screenshot UI/black margins are cropped, only the MS TREND brand area is cleaned, the exact supplier code is retained, and a small Dar Maram Store wordmark is added. These are unapproved local previews only; they have not been committed to GitHub or imported into the app. Keep the supplier codes; do not use the previews in the catalog until the user approves them and supplier price/size data is available.
- The remaining WordPress candidate images (IDs 71, 72, 74, 75, 77, 80, 81, 82) have no verified MS code mapping and remain excluded.
- Exclude primary-site media IDs 37–40 (temporary Pexels/reference images), IDs 11, 14, 15, 16, 17 (campaign/hero/category assets), and ID 106 (approved design screenshot) from the product catalog.
- The separate `darmaramstore1.wordpress.com` library contains generic design/reference assets, not verified inventory.
- The CSV importer rejects duplicate codes, unknown categories, missing images, HTTP image links, and unsafe paths. It accepts local original images under `android-app/app/src/main/assets/products/` or HTTPS image URLs; it does not invent replacement images.

## Functionality and remaining gaps
- Cart and favorites are stored locally on the device.
- The cart prepares a WhatsApp message stating cash on delivery and asking the store to confirm availability, price, and delivery cost. Sending the message is not order acceptance.
- There is no product API, central inventory/pricing backend, customer-account service, or server-side checkout/payment processing.
- The app is a WebView wrapper around the bundled storefront, not a fully native Android UI.
- No device-level installation test has been performed in this audit.
- The signing certificate is self-issued by the store, not Google Play App Signing. Signature verification does not establish malware safety; sideloaded installation may still trigger Play Protect warnings.

## Other workflow issue observed
- The CodeQL workflow on `main`, run [45952610040](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/45952610040), failed during job setup on 2026-11-27 with the exact error: `The actions actions/checkout@v7 and github/codeql-action/init@v4 are not allowed in darmaramstore/Dar-Maram-store- because all actions must be pinned to a full-length commit SHA.`
- This CodeQL failure is separate from the Android Release and Debug workflows, both of which succeeded. The CodeQL workflow was not modified in this task.

## Next work
1. Match the nine candidate WordPress clothing images to actual MS supplier codes and verified product details; do not import unmatched images.
2. Add only confirmed supplier rows and original images to the CSV/assets.
3. Rebuild and test real product cards, cart, favorites, and WhatsApp handoff using the actual supplier catalog.
4. Perform device-level installation, navigation, and WhatsApp handoff tests before any store submission.
5. Review and pin the unpinned actions in the CodeQL workflow separately, without changing `main` unless explicitly approved.

No public release, deployment, domain connection, merge to `main`, or app-store submission has been performed.


## Audit update — 2026-12-01
- GitHub repository permissions were confirmed: admin, maintain, and push are available to the connected account.
- Current review branch: `app-review/repro-build-20261130`. GitHub compare reports 32 commits ahead of `main` and 0 behind after the two 2026-12-01 workflow-hardening/rebuild-trigger commits. The earlier 27-commit figure above is stale.
- `main` remains at `815c0efaab4b46af9d85c6c5127e36f75cac78a2`; no changes were made to it.
- Commit `a84f9be16bcd6b42d325db39e6160a03ac940988` pins the CodeQL workflow actions: `actions/checkout` to `3d3c42e5aac5ba805825da76410c181273ba90b1` (v7.0.1), and both CodeQL init/analyze actions to `33d7b85da1a04171e211befe2c739303b9a4c066` (v4.39.3). The workflow now also runs on `app-review/**` pushes so the fix can be validated without changing `main`.
- Commit `ae2229d94f4a332c87aac16ad66b220014a7f59b` updates the Android review build trigger for 2026-12-01. The connector's commit-status endpoint currently returns no status records for that commit, and the available GitHub integration does not expose a list-all-workflow-runs operation; therefore a new 2026-12-01 Actions run/result has not been confirmed in this audit.
- The latest verified installable APK remains from Release run `46405050021` on 2026-11-30, artifact `15369979940`, source commit `06279b1f2fac1636ce954e7b8cf0c9c7380e35f9`. It was downloaded again on 2026-12-01. The artifact ZIP digest matches GitHub's recorded digest, the ZIP integrity test passed, and the extracted APK SHA-256 matches the workflow-generated checksum: `c7dc22c6e80233f3f6169ee7fd4081c10b74950ddaa99d666da68a1b6fb3fa60`.
- The successful Release job log confirms `BUILD SUCCESSFUL`, APK V1 and V2 signature verification true, one signer, and certificate SHA-256 `3f2571040fe06bea618286bd1fbb26621133bb9643837e988655ad632592555a`.
- The supplier catalog remains header-only; no product rows, prices, sizes, or unapproved preview images were imported.
- No public release, deployment, domain connection, merge to `main`, or app-store submission has been performed.


## Audit update — 2026-12-02

- Rechecked repository permissions: admin, maintain, pull, and push are available. The repository remains public; the review branch is therefore readable publicly, but no public GitHub Release or store publication was created.
- GitHub compare reports `app-review/repro-build-20261130` is 33 commits ahead of `main` and 0 behind. `main` remains at `815c0efaab4b46af9d85c6c5127e36f75cac78a2`.
- The 2026-12-01 signed Release workflow run [46631931701](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/46631931701), run number 17, on commit `ae2229d94f4a332c87aac16ad66b220014a7f59b`, completed successfully. All 14 release steps succeeded, including signing-secret validation, catalog tests/import, Gradle release build, apksigner verification, checksum generation, artifact uploads, and removal of the temporary signing key.
- The release log reports 9 catalog tests passed, 0 supplier products validated, and explicitly states that the empty CSV template generated no placeholder products or images. Gradle reported `BUILD SUCCESSFUL in 27s`.
- Signed APK artifact ID: `15479950521`; AAB artifact ID: `15480205122`; checksum artifact ID: `15477754883`. Debug APK artifact ID: `15480005451`. These artifacts were unexpired at this audit and expire 2026-12-15 around 10:59 UTC.
- Downloaded the signed APK artifact ZIP and confirmed its SHA-256 matches GitHub's artifact digest: `b00be15e13b4cfb26aa4f024e4dbb90fd8c92a29f616c9363ad3406c6f17be28`. ZIP integrity passed. Extracted `app-release.apk` is 370,325 bytes, identified as an Android APK, and contains `AndroidManifest.xml`, `classes.dex`, and V1 signature entries. Its SHA-256 `f373ad04665a0ebcc7bac5a9c45c88fabd014ac705c33b0d0bce5df9faf8b39f` matches the workflow-generated checksum file exactly.
- AAB artifact ZIP digest matches GitHub's digest `aaba982687907428219e2b985e5fc06c64622170f6e3eae0768ef85f02cefc43`; extracted AAB SHA-256 `414718eae64e41f379e6d200f903dc305ccbd73b7a6bca3c7ccea7614c250af6` matches the workflow checksum.
- Release log confirms apksigner V1 and V2 verification are true. V3/V3.1/V3.2/V4 are false. Certificate SHA-256 remains `3f2571040fe06bea618286bd1fbb26621133bb9643837e988655ad632592555a`.
- Debug workflow run [46631931756](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/46631931756), run number 52, also succeeded and uploaded debug APK artifact `15480005451`.
- CodeQL run [46632222086](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/46632222086), run number 55, succeeded after action pinning. Checkout and CodeQL actions are pinned to full commit SHAs in the review branch.
- Inspected Android source: the launcher activity opens `file:///android_asset/index.html` directly; no splash/intro screen is configured. The bundled page is Arabic RTL, uses the black/gold/cream palette, includes the WhatsApp link `https://wa.me/201119301092`, the full store address, and cash-on-delivery wording. No Shopify, medical/pharmacy, returns/exchanges, or extra payment method text was found in the inspected storefront.
- The app remains a WebView wrapper with local cart/favorites. The catalog CSV is still header-only; the importer generated 0 products and the product grid remains intentionally empty. No product image, supplier code, price, or size was added.
- No source-code or product-catalog changes were made in this audit. No merge to `main`, public GitHub Release, deployment, domain connection, or app-store submission was performed.



## Audit update — 2026-12-07

- Repository permissions were rechecked: admin, maintain, pull, and push are available. Repository visibility is public.
- The review branch `app-review/repro-build-20261130` points to `d921de8f8cc729651d9cca5ab3d79786553dfbeb`. GitHub compare reports 35 commits ahead of `main` and 0 behind. `main` remains unchanged at `815c0efaab4b46af9d85c6c5127e36f75cac78a2`.
- The December 6 change only updated `android-app/BUILD_TRIGGER.txt` to trigger a clean verification build; it did not add product records, images, prices, sizes, or alter the app's bundled storefront source.
- Signed Release workflow [run 47641147737](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/47641147737), run number 18, completed successfully on 2026-12-06. All 18 job steps succeeded, including catalog validation/import, Gradle signed APK/AAB build, apksigner verification, checksum generation, all three artifact uploads, and temporary signing-key cleanup.
- Debug workflow [run 47641147742](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/47641147742) completed successfully; all build and upload steps succeeded.
- CodeQL Advanced [run 47641147771](https://github.com/darmaramstore/Dar-Maram-store-/actions/runs/47641147771) completed successfully; Checkout, Initialize CodeQL, and Perform CodeQL Analysis all succeeded on the review branch.
- New signed APK artifact ID: `15983868735`; AAB artifact ID: `15983868738`; checksum artifact ID: `15984425963`. GitHub reports all three unexpired, expiring 2026-12-20 around 10:57 UTC.
- Downloaded the new APK artifact ZIP (366,724 bytes), verified its ZIP structure, and extracted `app-release.apk` (370,325 bytes). The extracted file is identified by the system as an Android package and contains `AndroidManifest.xml`, `classes.dex`, bundled `assets/index.html`, and V1 signature entries. Its SHA-256 is `13dfcbdbb31d380bc6739348899478779b64735d33bf5c115f8f09492b48814c`, matching the checksum file downloaded independently from artifact `15984425963`. The workflow's apksigner verification step succeeded. The local audit environment did not have the `apksigner` executable, so no independent local certificate inspection was performed.
- The release workflow generated an AAB successfully and uploaded it as artifact `15983868738`; the AAB was not downloaded or independently inspected in this audit.
- The supplier CSV remains header-only. The catalog validation/import step succeeded but no supplier products were imported. No product placeholders or unapproved image edits were added.
- No changes were made to `main`; no public GitHub Release, public deployment, domain connection, or app-store submission was created. No device-level Android installation test was performed.
