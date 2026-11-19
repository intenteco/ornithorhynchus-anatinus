# *Ornithorhynchus anatinus* (Shaw, 1799) — Platypus

**Repository:** `https://github.com/intenteco/ornithorhynchus-anatinus`  
**Taxon Locators:** `urn:qualia:taxon:ornithorhynchus_anatinus` · `did:q42:taxon:ornithorhynchus_anatinus`  
**Work-Packet Status:** `ECO-WP-12A` (Research, Taxonomic/Anatomical/Allometric Ontology, Sealed `.q42` Volumes & Claims Ledger) and `ECO-WP-12B` (110-Part 3-Layer Zoological CAD, 24-Joint `monotreme_semi_aquatic` PGA Rig, `chiang_hair` BSDF, `.emf`, `.qac`, `.hmc` & Orthographic Previews) complete; `ECO-WP-GATE-W3` human domain/visual/rights review pending (`reported_status: "incomplete"`).

---

## 1. Taxonomic Concept & Verified Identifiers

*Ornithorhynchus anatinus* (Shaw, 1799) (originally described as *Platypus anatinus* Shaw, 1799; historical synonym *Ornithorhynchus paradoxus* Blumenbach, 1800) is an egg-laying, semi-aquatic monotreme and the sole extant species of family Ornithorhynchidae (order Monotremata). Across the South-Eastern Australian corridor, it inhabits permanent freshwater creeks, rivers, and pools from the Northern Rivers / Clarence / Hunter through the Snowy / Tumut / Murrumbidgee to the Yarra and Goulburn catchments.

| Scheme | Identifier / URI | Status | Notes |
|---|---|---|---|
| Qualia Taxon URN | `urn:qualia:taxon:ornithorhynchus_anatinus` | Asserted | Primary QualiaDB concept URI |
| Q42 DID Locator | `did:q42:taxon:ornithorhynchus_anatinus` | Asserted | Unallocated mathematical locator |
| Australian Faunal Directory (AFD) | `https://biodiversity.org.au/afd/taxa/ac61fd14-4950-4566-b384-304bd99ca75f` | Verified | Accepted taxon *Ornithorhynchus anatinus* (Shaw, 1799) |
| Atlas of Living Australia (ALA) | `https://bie.ala.org.au/species/https://biodiversity.org.au/afd/taxa/ac61fd14-4950-4566-b384-304bd99ca75f` | Verified | Species profile & regional occurrence records |
| GBIF Backbone (Species) | `https://www.gbif.org/species/2433376` (`GBIF:2433376`) | Verified | Accepted species (*Ornithorhynchus* genusKey `2433375`, familyKey `5940`, orderKey `791`) |
| NCBI Taxonomy | `NCBITaxon:9258` | Verified | *Ornithorhynchus anatinus* (genus `NCBITaxon:9257`; karyotype `2n=52`, 10 sex chromosomes) |
| NSW DCCEEW / BioNet | `https://www.environment.nsw.gov.au/topics/animals-and-plants/native-animals/native-animal-facts/platypus` | Verified | NSW native animal facts & BioNet records |
| Victorian Biodiversity Atlas / DEECA | `https://vba.biodiversity.vic.gov.au/` | Verified | Listed **Vulnerable** in Victoria under the *Flora and Fauna Guarantee Act 1988* |
| Australian Platypus Conservancy (APC) | `https://platypus.asn.au/` | Verified | Electroreception, morphometrics & riparian conservation authority |

---

## 2. Anatomical Subsystems (`UBERON`) & Semi-Aquatic Monotreme Biomechanics

All anatomical subsystems are keyed to `UBERON` identifiers in [`ontology/taxon.ttl`](ontology/taxon.ttl) and [`ontology/index.ttl`](ontology/index.ttl):

- **`electrosensory_duck_bill_and_cranium` (`UBERON:0000975` & `UBERON:0001456`, `UBERON:0003129`, `UBERON:0004096`):**
  - Pliable, smooth, leathery slate-black dorsal bill shield and lower mandibular bill (`~60 mm` × `~50 mm`) with backward-extending frontal and mandibular **cutaneous shield flaps** at the bill base
  - Paired dorsal sub-terminal slit nostrils closing during dives
  - **~40,000 mucous-gland electroreceptors (`ampullary_electroreceptor`, `50–250 uV/cm` sensitivity)** + **~60,000 push-rod mechanoreceptors (`push_rod_mechanoreceptor`, `20 um` displacement threshold)** arrayed in parasagittal stripes for bimodal electrolocation
  - Expansible cheek pouches with four keratinous grinding pads replacing shed deciduous juvenile molars
  - Combined eye-and-ear facial groove (**`ocular_auricular_furrow`**) that closes watertight when diving, bordered ventrally by pale buff-cream suborbital eye spots
- **`hydrodynamic_torpedo_torso_and_paddle_tail` (`UBERON:0001130` & `UBERON:0002415`, `UBERON:0002416`, `UBERON:0002099`, `UBERON:0000162`):**
  - Dorsoventrally streamlined low-slung semi-aquatic torso (`~0.45–0.55 m` typical total length; `0.39–0.60 m` full adult range)
  - Dense dual-layer waterproof pelage (`~800–900 hairs/mm²`) trapping an insulating air boundary layer: rich dark umber-brown dorsum, warm chestnut-brown flanks, and silvery-amber/ochre-cream ventrum
  - Broad, dorsoventrally flattened **beaver-like fat-storing paddle tail** (`UBERON:0002415`, storing ~40–50% of body lipid reserves) and monotreme cloaca (`UBERON:0000162`)
- **`webbed_rowing_forelimbs_and_venom_spurred_hindlimbs` (`UBERON:0002102` & `UBERON:0002103`, `UBERON:0002398`, `UBERON:0002387`, `UBERON:0001465`):**
  - Sprawled monotreme pectoral girdle (T-shaped interclavicle, coracoid, epicoracoid) driving alternating-stroke **fan-webbed forepaws** where the leathery swimming web extends beyond the 5 curved digging claws underwater and folds beneath the palm on land
  - Partially webbed 5-clawed steering hind feet bearing the hollow **keratinous tarsal/calcaneal venom spur (`calcaneal_venom_spur`, `~15 mm`)** connected to the crural venom gland in males
- **`osteology_and_myology` (`UBERON:0001434` & `UBERON:0001630`, `UBERON:0002228`, `UBERON:0003661`, `UBERON:0000976`, `UBERON:0000981`, `UBERON:0002356`, `UBERON:0001498`):**
  - Splayed premaxilla/maxilla bill rostrum, **17 thoracic ribs** plus free cervical ribs, monotreme T-shaped interclavicle & paired epipubic bones, humeral/femoral rotational swimmers' musculature (`latissimus dorsi`, `pectoralis`, `teres major`, `triceps`), and 24-joint `ornithorhynchid_semiaquatic` PGA rig

---

## 3. Biophysical, Morphometric, Allometric & ROM Parameters

| Parameter | Range / Value | Notes |
|---|---|---|
| Total length | `0.39 – 0.60 m` (typical `0.45–0.55 m`) | Females mean `0.43 m`, males mean `0.50 m` |
| Adult mass | `0.70 – 3.00 kg` | Females `0.70–1.70 kg`, males `1.20–3.00 kg` |
| Basal Metabolic Rate (BMR) | `1.90 – 2.15 W` | Monotreme scaling ($\text{BMR}(M) = 1.68 \cdot M^{0.75}\text{ W}$; $T_b \approx 32.0^\circ\text{C}$) |
| Swimming speed & dives | `0.55 m/s` cruise / `1.35 m/s` burst | `30–140 s` typical dive (up to `600 s` max); `5–20 m` earth bank burrows |
| Allometric segment scaling | $L_{\text{total}} = 0.44 M^{0.32}$, $L_{\text{bill}} = 0.056 M^{0.28}$ | $L_{\text{tail}} = 0.118 M^{0.33}$, $A_{\text{foreweb}} = 0.0028 M^{0.66}\text{ m}^2$ |

### Joint Range of Motion (`q42:rom:*`, Radians)

| Joint | Healthy Min (rad) | Healthy Max (rad) | Injury Threshold (rad) | Post-Injury Guarding |
|---|---|---|---|---|
| `shoulder` | `-1.15` | `+1.25` | `1.45` | `q42:obligateForelimbRowingUnloadAndBankRetreat` |
| `elbow` | `-1.75` | `-0.15` | `-1.98` | `q42:obligateForelimbRowingUnloadAndBankRetreat` |
| `wrist` | `-1.22` | `+0.72` | `-1.42` | `q42:obligateForelimbRowingUnloadAndBankRetreat` |
| `hip` | `-0.78` | `+1.05` | `1.28` | `q42:obligateInjuredAsymmetricSwimAndBurrowRest` |
| `knee` | `-1.62` | `-0.12` | `-1.82` | `q42:obligateInjuredAsymmetricSwimAndBurrowRest` |
| `ankle` | `-0.88` | `+0.96` | `1.18` | `q42:obligateInjuredAsymmetricSwimAndBurrowRest` |
| `spine` | `-0.48` | `+0.52` | `0.75` | `q42:obligateBurrowShelterRetreat` |
| `neck` | `-0.55` | `+0.48` | `0.95` | `q42:obligateBurrowShelterRetreat` |
| `tail` | `-0.58` | `+0.48` | `0.72` | `q42:obligateInjuredAsymmetricSwimAndBurrowRest` |

### `InstanceState64` Ontogenetic Stages

Deterministic 64-byte per-instance phenotype parameterization (`seed`, `ontogenetic_age_norm`, `height_scale`, `site_vigor`, `environmental_stress`, `sex_dimorphism_flag`, `calcaneal_spur_active`, `web_deploy_01`, `tail_fat_reserve_01`) spans:
1. `burrow_hatchling_puggle` (`0.00–0.20`, deciduous molar caps, inside maternal nesting chamber)
2. `juvenile_emergent` (`0.20–0.48`, first stream emergence, molar shedding to keratinous pads)
3. `adult_female` (`0.48–1.00`, `2n=52 10X`, spur absent/regressed, nesting burrow excavator)
4. `spurred_adult_male` (`0.48–1.00`, `2n=52 X1Y1X2Y2X3Y3X4Y4X5Y5`, functional crural venom gland & `calcaneal_venom_spur`)

---

## 4. Freshwater Riparian Ecology & South-Eastern Australian Biocultural Provenance

- **Benthic Electro-Foraging (`ro:0002470`, `ro:0002303`):** Feeds along stream beds on Trichoptera, Ephemeroptera, and Diptera larvae, freshwater glass shrimp (*Paratya australiensis*), and yabbies (*Cherax destructor*) within permanent freshwater creeks and rivers (`ENVO:01000253`, `ENVO:00000022`) bordered by *Eucalyptus camaldulensis* and *Dicksonia antarctica* riparian corridors.
- **Biocultural Custodianship (Social Permissive Commons `SPC`):**
  Attributed across **Bundjalung, Gumbaynggirr, Dharug, Gundungurra, Yuin, Ngarigo, Walgalu, Wiradjuri (*Biladurang*), GunaiKurnai, Wurundjeri, Boonwurrung, and Wadawurrung Country** under Local Contexts TK/BC and CARE Principles.

---

## 5. Repository Artifacts & Verification (`ECO-WP-12A` & `ECO-WP-12B`)

| Artifact | Purpose / Metrics | Bytes | SHA-256 | Status |
|---|---|---|---|---|
| [`synth.project.json`](synth.project.json) | Synth project descriptor (`synth.project/v1`) | `656` | — | Authored |
| [`.synth/bookmarks.json`](.synth/bookmarks.json) | Authoritative AFD, ALA, GBIF, NCBI, NSW DCCEEW, NSW BioNet, Vic VBA, APC, TERN & TK/BC URLs | `4,622` | — | Authored |
| [`.synth/jobs.json`](.synth/jobs.json) | Reproducible Turtle → `.q42` compile job definitions | `1,625` | — | Authored |
| [`ontology/taxon.ttl`](ontology/taxon.ttl) | Taxon concept, `UBERON` subsystems, ROM bounds, `InstanceState64`, trophic & Country graph | `34,984` | `51544e765931eed2597c7d403c086166a307bed02bc8aab161c7099f2fefbfa9` | Compiled (`516` quins) |
| [`ontology/index.ttl`](ontology/index.ttl) | DCAT dataset & distribution manifest | `6,164` | `4a36cb4bb2910c31a0ce5d295daa0b31a61b586c20a325a1e035870a71bd86f4` | Compiled (`76` quins) |
| [`dist/taxon.q42`](dist/taxon.q42) | Sealed NQuin taxon & biophysical ontology | `45,411` | `2b8e66134daafa6a75486e94b3cbac9b99d1f274a01affb7d809b4865386364f` | Compiled & SPARQL-verified |
| [`dist/index.q42`](dist/index.q42) | Sealed NQuin package index | `7,912` | `f3a64f232a818012b2a5126d9f74be9ce8dad2a2f4d6f3027c251b80105e0d90` | Compiled & SPARQL-verified |
| [`source/ornithorhynchus-anatinus.vibe`](source/ornithorhynchus-anatinus.vibe) | 110-part 3-layer zoological CAD (20–24 pt cubic lofts, `boolean_3d` dorsal nostrils, `monotreme_semi_aquatic` 24-joint rig, `chiang_hair` BSDF) | `360,333` | `a937b485b9d8433ef2e4c89d621ddc42fe2361efc23a83dbcbd1e372fd7c6908` | Produced (`ECO-WP-12B`) |
| [`source/actuation.vibe`](source/actuation.vibe) | `InstanceState64` stages, alternating forelimb rowing, benthic electro-foraging, calcaneal spur defense & aura hooks | `7,706` | `cd6a66250107cc8056edf96fe488279af254b5646d098d91c1e445271089ce82` | `vibe_check` passed |
| [`dist/ornithorhynchus-anatinus.hmc`](dist/ornithorhynchus-anatinus.hmc) | Verified Hypermedia Container (`production16`, `strict_replay_verified: true`, 12 resources) | `3,609,632` | `877b99a8d6da14714e3d3aaaa521003462d5abf1352c2f30216eb902244902ed` | Produced (`ECO-WP-12B`) |
| [`dist/ornithorhynchus-anatinus.10d`](dist/ornithorhynchus-anatinus.10d) | 3-layer zoological CAD manifold (`43,095` triangles, `21,847` vertices, grounded `y = 0.0`) | `617,416` | `5f000c52462798107a8e4e5d8f2b29a196327ad998812efeafc406c52360ec2c` | Produced & visually inspected |
| [`dist/ornithorhynchus-anatinus-pbr.10d`](dist/ornithorhynchus-anatinus-pbr.10d) | Topology/BVH 10D PBR torso compilation | `369,328` | `febe7b20f81fd1d3aefb5f9c9524597b55256964f56f5ee7df4b0bed087e4734` | Produced (`ECO-WP-12B`) |
| [`dist/ornithorhynchus-anatinus-field.emf`](dist/ornithorhynchus-anatinus-field.emf) | Endothermic core (`32.0 C`, `1.99 W`) & bill electrosensory dipole (`50–250 uV/cm`) `.emf` field | `1,053,824` | `727987e1e26960418bcdf96ab661722957f93ff4de20dabc3c1721ffb8236789` | Produced (`ECO-WP-12B`) |
| [`dist/ornithorhynchus-anatinus-call.qac`](dist/ornithorhynchus-anatinus-call.qac) | Soft low-frequency burrow growl/cluck (`140–520 Hz`, `145 Hz` fundamental) `.qac` v1 audio | `972,416` | `d157a4a5e51d1f72a7fe380c39a1c8ccef2c1f80a21f3e2c279b94aee63be317` | Produced (`ECO-WP-12B`) |
| [`dist/rig-packet.json`](dist/rig-packet.json) | 24-joint `monotreme_semi_aquatic` behavioral packet (`foraging_sniff` macro) | `317` | `4b20fdc5837a10890d070c48bae505f6214737b998ecb11d7aed9cafaf793d4c` | Produced (`ECO-WP-12B`) |
| [`dist/receipt.json`](dist/receipt.json) | `synth.production-receipt/v1` production & replay receipt | `5,420` | `9310eebac054c44d03202336602ca28fb340f6cd76b2f909eaf74a266298656e` | Produced (`ECO-WP-12B`) |
| [`previews/`](previews/) | Native 2048×2048 orthographic PNGs (`front`, `side`, `three-quarter`), `turnaround.png`, `blueprint.svg`, `spectral-slice.png`, `fur-*.png`, `hair-bsdf.png`, `review-receipt.json` | — | `review-receipt.json`: `7498d991...` | Inspected (`ECO-WP-GATE-W3` pending) |
| [`dossier/claims.json`](dossier/claims.json) | Pinned 193-row + `VERT-01..VERT-14` claims ledger (`2026-10-24.2`) | `213,304` | `d860cee09c034b05208533eda5c9d1f588bbc1bdb4111d30b5708e684a9f1910` | Updated (`reported_status: "incomplete"`) |
