# Character bank: 35 characters

All share one style: white ball head (#fdf9f6), dot eyes, line mouth, thin dark stick limbs, ball hands, dark warm ink outline (#241726) heavier on the lower edge, body ~1.5–2 heads, costume = identity. Exact colours/shapes live in `code/src/engine/chars/charparts.ts` (LOOKS + SHAPES); the rig (walk, grip a cart, carry a basket, gaze, 16 expressions, mouth shapes) is `rig.tsx`.

| # | id | role | age | costume | shape |
|---|---|---|---|---|---|
| 1 | `goldman` | Store owner / inventor hero | adult man | fedora, round glasses, navy suit, apron, red tie | proud dumpling-shaped ball head |
| 2 | `woman` | Shopper | adult woman | teal cloche hat, orange dress with cream dots | round egg head, pert hat |
| 3 | `man` | Strong worker | adult man | grey flat cap, cream shirt, blue overalls, big arms, mustache | square ball head, wide |
| 4 | `grandma` | Grandma | elderly woman | white bun, glasses, purple dress with lace | soft pear, a bit smaller |
| 5 | `youngman` | Young man | young man | straw boater, slick hair, mustard vest, navy trousers | ball head, rakish hat |
| 6 | `youngwoman` | Young woman | young woman | wavy blond hair, teal dress with light dots | round egg |
| 7 | `shopper` | Tired shopper | adult woman | orange cloche, blue dress with dots | round |
| 8 | `shopper2` | Gentleman shopper | adult man | grey fedora, brick-red suit, mustache | squarish |
| 9 | `kid` | Kid | child | teal cap, mustard shirt, blue shorts | round, big head, small body |
| 10 | `magee` | Old inventor | elderly man | tan fedora, grey hair, brown suit, glasses, mustache | ball head, slight forward lean |
| 11 | `preacher` | Stern preacher | adult man | black fedora, black suit, white collar | narrow, stiff |
| 12 | `rancher` | Rancher | adult man | wide tan hat, brown vest, blue trousers, mustache | wide square jaw |
| 13 | `cop` | Policeman | adult man | navy police cap, navy uniform, gold buttons, mustache | square jaw, upright |
| 14 | `nurse` | Nurse | adult woman | white cloche with teal band, white dress, teal trim | round egg |
| 15 | `teacher` | Teacher | adult woman | hair bun, glasses, mustard dress | soft round |
| 16 | `banker` | Banker | adult man | black fedora, grey suit, red tie, mustache | squarish, leans back |
| 17 | `oldman` | Old man | elderly man | brown flat cap, white hair, glasses, brown vest | soft, leans forward, a bit smaller |
| 18 | `paperboy` | Paperboy | child | red cap, cream shirt, grey shorts | round, big head |
| 19 | `mechanic` | Mechanic | adult man | blue cap, blue overalls over cream shirt, big arms | wide square jaw |
| 20 | `baker` | Baker | adult woman | wavy hair, pink dress with dots, apron | round |

## The Gulf cast (21-27, from the worked example قصّاص الأثر)
| # | id | role | costume | shape |
|---|---|---|---|---|
| 21 | `tracker` | Bedouin tracker, the hero | cream thobe, red-white checked shemagh to the shoulders, black two-cord igal, black jaw beard + goatee + moustache, sandals; stern by default | long bean, leans toward the ground he reads |
| 22 | `driver` | young driver | white thobe, white ghutra + igal, clean-shaven, dark leather shoes | round, young |
| 23 | `smoker` | front-right passenger | grey-beige thobe, black parted hair, stubble, shoes with thick zig-zag soles (they leave the marked print) | square jaw |
| 24 | `barefoot` | back passenger | off-white thobe, white knitted kufi, thin moustache, bare white feet with toes | egg, kufi askew |
| 25 | `officer` | police officer | khaki-olive uniform with pockets, gold badge, belt + holster, peaked cap, moustache | square jaw, stiff |
| 26 | `officer2` | police officer | grey-green uniform, beret | dumpling |
| 27 | `guard` | farm watchman | dark-green work jacket over a beige thobe, maroon beanie, moustache; sleepy by default | soft pear, slumped |

Head wear (`wear`): shemagh, ghutra (+ `igal`), kufi, peaked, beret, beanie. Robes: `outfit: 'thobe'` (feet show
below the hem), `'uniform'`. Feet: sandal, tread (patterned sole; `PersonP.sole: 'L' | 'R'` lifts a heel to show
it), bare. `printTex` draws matching footprint decals for the sand.

Acts added with this cast: `crouch` (reads the ground, hips through the legs, all views), `lift` (right fist to
the chin holding a prop, a small shake after 20 frames), `sitLow` (on a low seat, `PersonP.seat` = hip height, default 0.2 m).
Props in hands: `charPts(person, f, cam, vel).handR` is the world point; pull the prop 5 cm toward the camera.

## The studio staff (28-35, from tutorial 04's studio)
| # | id | role | costume |
|---|---|---|---|
| 28 | `mascot` | the channel's host (the viewer) | red knitted beanie, white tee, charcoal trousers, red sneakers; cheeky smirk |
| 29 | `measurer` | المقيّس | white lab coat over a pale-blue thobe, round glasses, pencil behind the ear, tape measure |
| 30 | `artist` | character artist | black beret, paint-stained apron with brushes, goatee |
| 31 | `builder` | set builder | yellow hard hat, denim shirt, tool belt, big arms |
| 32 | `lighter` | lighting tech | teal cap with a headset, black tee, gaffer tape |
| 33 | `director` | المخرج | backwards cap with sunglasses on it, orange scarf, dark vest |
| 34 | `inspector` | المفتّش | checked flat cap, grey thobe, moustache, squint |
| 35 | `judge` | الحكم | black bisht with a gold edge, white ghutra + igal, grey beard, glasses |

Acts added with the staff: `raise2` (both hands up holding a card; `PersonP.tool: 'card'`, text in `PersonP.card`),
`hammer` (`tool: 'hammer'`, bench height `PersonP.desk`), `megaphone` (`tool: 'megaphone'`), `reject` (a firm swipe
"no"), `write` (`tool: 'pencil'`, desk height `PersonP.desk`).

## Make your own
Copy any entry in LOOKS/SHAPES and change: hat (fedora/cloche/cap/boater), hairStyle (part/bob/bun/slick/kid/wave), outfit (suit/vest/overalls/dress/kid), main/second/accent colours, glasses, mustache, apron, dots, scale (kids ~0.65), wide (big men ~1.1–1.2). Add the new id to the `Who` type.

Expressions (`Expr` in charparts.ts): neutral, happy, fake, sad, smirk, worried, surprised, closed, wink, angry, smug, tired, proud, rage, grin, shock, stern, sleepy, plus talking mouth shapes. A character can have its own default expression (`Look.expr`).