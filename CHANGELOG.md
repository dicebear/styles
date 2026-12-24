# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This repository ships the DiceBear avatar styles as pure JSON definition files
(distributed via npm, Composer, PyPI, crates.io, Go modules, pub.dev, and
NuGet).
Versions track the DiceBear release line.

## [Unreleased]

### Added

- **New style: Birds.** One bird seen from the side, on a branch, a fence, a
  wire or one of seven other perches. There are 5 bodies, 9 wings, 8 tails, 10
  beaks and 6 crests. The breast can have a pattern such as bars or flecks, the
  head a marking such as a cap or a mask. All birds look friendly. The smiling
  eye hides the marking on the head with `hides`, so the style needs DiceBear
  11.2. Hand-authored, CC0 1.0.
- **New style: Jonna Bots.** A robot from the shoulders up, in the look of
  Jonna. The head is a machine such as a radio, a toaster or an oven, turned
  slightly to the left, and the face sits on a plate or screen in a second
  color. There are 13 heads, 18 pairs of eyes, 14 mouths, 8 necks and 15 parts
  on top of the head, from antennas to a propeller. Most faces are friendly.
  About 9 % have sad, worried or cross features, and `mood:positive` leaves them
  out. Some eyes hide the brows with `hides`, so the style needs DiceBear 11.2.
  Hand-authored, CC0 1.0.
- **New style: Group.** Two to five rounded figures close together, as an avatar
  for a team, a channel or a shared workspace. 16 layouts set how many there are
  and who stands where. Each figure has its own color, shape and face, out of 11
  shapes, 15 pairs of eyes and 11 mouths. In about 11 % of the groups at least
  one figure looks sad or worried, and `mood:positive` leaves those faces out.
  The colors use `minContrast`, so the style needs DiceBear 11.1. Hand-authored,
  CC0 1.0.
- **Jonna and Jonna Kids:** More expressions, hair and clothes. Jonna grows from
  154 to 189 variants, Jonna Kids from 126 to 151.
  - Both styles get the eyes `downward`, `happyTears`, `sad`, `sideways`,
    `stern` and `wide`, the brows `cross` and `skeptical`, and the mouths
    `braces`, `gasp`, `sideGrin`, `uneasy` and `wail`. New for the hair are
    `bubblePonytail`, `earmuffs`, `flapHat` and `skullcap`, and for the clothes
    `neckerchief`. The skullcap is a brimless cap with a narrow band, a shape
    that is worn across many cultures.
  - Jonna also gets the brows `peaked`, the mouths `grimace` and `tongue`, the
    hair `fedora`, `mullet` and `slickedBack`, the glasses `hexagon`, and the
    clothes `denimJacket`, `diamonds`, `leafShirt`, `offShoulder` and `puffer`.
  - Jonna Kids also gets the eyes `tearful`, the mouth `frown`, the hair
    `bearBeanie` and `halfUp`, the glasses `shades`, and the clothes `daisies`
    and `planet`.
- **Jonna:** A new component `neckwear` with `beads`, `chain`, `choker`,
  `headphones` and `pendant`. `neckwearProbability` is 18 % by default, and
  `neckwearColor` sets the color. The headscarf and clothes that close the neck
  hide it.

### Changed

- **Jonna and Jonna Kids:** With the new variants and the redrawn mouths, about
  97 % of the Jonna avatars and 89 % of the Jonna Kids avatars look different
  than in 11.2.1. Sad, worried or cross features now show up on about 6 % of the
  avatars in both styles, up from 4 % and 3 %. `mood:positive` still leaves them
  out.
- **Jonna Kids:** The style needs DiceBear 11.2, because eyes with tears hide
  the glasses with `hides`.
- **Initials:** Redrawn, so every seed looks different than in 11.2.1.
  - The letters are white or almost black, whichever stands out more from the
    background, and no longer tinted. With the default colors their contrast is
    now at least 4.8 to 1, up from 3.1 to 1. They are also a little smaller and
    heavier, so wide pairs such as WM keep their distance from the edge of a
    round avatar.
  - Behind the letters lies a quiet pattern in the tone of the background. The
    new component `pattern` has the variants `planes` and `lines`, and the
    components of the same names hold 14 and 6 motifs. `patternVariant` picks
    one kind, `planesVariant` and `linesVariant` pick the motif, and
    `patternProbability: 0` leaves a plain background.
  - The background has 20 muted colors, 12 dark and 8 pale. They were chosen so
    that any two can be told apart, also with red-green color blindness. A
    custom `backgroundColor` works as before.

### Removed

- **Initials:** The component `initials` with its variants `default` and `alt`,
  and with it the option `initialsVariant`. It switched the tint of the letters
  off, and there is no tint any more. `lettersVariant`, `textColor`,
  `fontFamily` and `fontWeight` stay.

### Fixed

- **Jonna and Jonna Kids:** Some open mouths ended in sharp corners, while every
  other line of the face ends round. This affected `laugh` and `open` in both
  styles, `cheer` in Jonna, and `gap` and `teeth` in Jonna Kids. Their corners
  are now as round as those of `grin`.

## [11.2.1] - 2026-12-20

A patch release that redraws the turban in Jonna and Jonna Kids. Both styles
still need the same DiceBear versions as in 11.2.0.

### Fixed

Only the avatars that wear a turban look different, about 2.4 % in Jonna and
1.5 % in Jonna Kids, and on those only the turban changes. Every seed still
picks the same variants.

- **Jonna and Jonna Kids:** The turban was drawn with pleats that met in a peak
  at the front, the shape of a dastar, and in Jonna Kids it had a knot on top
  like a patka. Both belong to one faith, while the two styles stick to headwear
  that is worn across many cultures. The turban is now a wrapped one: three
  layers of cloth round the head, slightly tilted, with a tucked end at the
  left temple. The variant name, weight and tags stay the same.

## [11.2.0] - 2026-12-02

A minor release with fixes for Jonna and Jonna Kids. Jonna now needs DiceBear
11.2, Jonna Kids still needs 11.1, and every other style also works with 11.0.

### Changed

- **All styles:** The definitions reference schema 3.2.0. Jonna needs DiceBear
  11.2, because its headscarf hides the beard with `hides`, and core 11.1
  rejects the definition. Every other style works with 11.1 as before.

### Fixed

These fixes change about 39 % of the Jonna avatars and 28 % of the Jonna Kids
avatars. Every seed still picks the same variants.

- **Jonna and Jonna Kids:** The case of a hearing aid lay on top of the ear. It
  now sits behind it, and the coil of the cochlear implant lies on the head
  instead of half beside it.
- **Jonna and Jonna Kids:** Earrings hung from the edge below the earlobe. They
  now hang from the lobe itself.
- **Jonna:** The beret left a gap at the right temple where the coil of an
  implant showed. A lock of hair fills it now.
- **Jonna and Jonna Kids:** The headscarf covered the neck and shoulders like a
  cape. It is now a loose cloth over shoulder-length hair with a fringe, wound
  once round the neck with one end over the shoulder, and it carries the tag
  `hairLength:medium`. In Jonna it hides the beard.
- **Jonna and Jonna Kids:** The cap, the bucket hat and the sun hat threw no
  shade, while the headscarf does. Their brims, and the rim of the helmet in
  Jonna Kids, now throw a light shade on the forehead.

## [11.1.0] - 2026-12-01

The first stable release of 11.1. Six styles are new: Bears, Gaze 3D, Jonna,
Jonna Kids, Shape Face and Skyline. Jonna and Jonna Kids need DiceBear 11.1, all
other styles also work with 11.0. The definitions are the same as in
11.1.0-rc.2.

## [11.1.0-rc.2] - 2026-12-01

### Changed

- **Jonna and Jonna Kids:** Vitiligo and birthmarks are rarer and closer to how
  often they occur in life. Vitiligo is down from 2.7 % to 0.7 % of the avatars
  in Jonna and from 4.2 % to 0.2 % in Jonna Kids. Other seeds pick different
  skin details because of it.

### Fixed

- **Jonna and Jonna Kids:** The coil of the cochlear implant was drawn on top of
  hats, headbands and turbans. It now lies below them and sits a little higher
  on the head.
- **Jonna Kids:** The straps of the bike helmet run in front of and behind the
  ear and meet in a buckle. The headscarf covers the hearing aid, which stuck
  out at its edge.

## [11.1.0-rc.1] - 2026-11-30

### Added

- **New style: Bears.** A bear from the shoulders up, in one of 32 outfits from
  hoodie to raincoat. Shading is flat, without gradients. Most faces are
  friendly. About 6 % of the bears blow a party horn in a cloud of confetti,
  and the sleeve of the raised arm follows the outfit. CC0 1.0.
- **New style: Gaze 3D.** A flat 3D variant of Gaze. The eleven shapes are slabs
  with a visible side, and the two eyes hover in front of them and cast a
  shadow. There are eleven pairs of eyes and four poses, each facing left or
  right. When animated, the slab glances to the other side and spins once
  around, while the eyes float and blink. `turnAnimation`, `hopAnimation`,
  `lookAnimation`, `hoverAnimation` and `blinkAnimation` switch the parts
  separately. Hand-authored, CC0 1.0.
- **New style: Jonna.** A person from the shoulders up, in three-quarter view.
  Flat colors make the shapes, and a dark line follows only part of their edges.
  There are 47 hairstyles and head coverings, 29 outfits, eight beards, hearing
  aids and eight skin tones. `minContrast` keeps neighboring colors apart, so
  the style needs DiceBear 11.1. Hand-authored, CC0 1.0.
- **New style: Jonna Kids.** Children in the look of Jonna, with their own
  proportions, faces and clothes. There are 47 hairstyles and head coverings and
  27 outfits. Like Jonna, it needs DiceBear 11.1. Hand-authored, CC0 1.0.
- **New style: Shape Face.** A flat, rounded shape with a small face, cut off by
  the edge of the picture. It comes in from one of eight directions. How far it
  is shifted and turned and how large it is varies from seed to seed, without
  fixed steps. There are 15 shapes, 13 pairs of eyes and 12 mouths. CC0 1.0.
- **New style: Skyline.** A tower with one or two lower buildings, as an avatar
  for a team, a workspace or a company. The fronts are white, and the side walls
  and lines share one color. There are 16 towers, 10 lower buildings and five
  ways to arrange them. Windows are off by default, `facadeProbability` gives
  them to the towers. CC0 1.0.

### Changed

- **Schema:** Every definition references `@dicebear/schema` 3.1.0 in its
  `$schema` URL, and every definition validates against it. Apart from that, the
  styles from 11.0.0 did not change.

## [11.0.0] - 2026-11-25

### Added

- **Cats:** Like the dogs, some cats have a toy lying in the corner behind the
  tail: a ball of yarn in the collar's color or a toy mouse, three times out of
  ten. `toyProbability` and `toyVariant` control it. The cats without a toy stay
  as they were.

### Changed

- **Pixel Art and Stripes:** Two changes from 11.0.0-rc.1 had no entry. Both
  came with the re-export of every definition with DiceBear Studio, and both
  change some avatars compared to 10.x.
  - **Pixel Art:** 10.x drew a beard through a mask in the hair color, so the
    darker the hair, the fainter the beard, and a black beard hardly showed.
    Every beard now shows in full, whatever the hair color, so seeds that draw
    a beard with dark hair look different.
  - **Stripes:** Both `body` layouts draw extra stripes at their edges and
    cover the corner that 10.x left empty. The stripes a seed drew before stay
    in place, but nearly every Stripes avatar gains one or more.
- **Icons, Pixel Art, Slice and Stripes:** Four variants were exact copies of
  another one and are gone: the icon `brightnessHigh` (same as `sun`), the
  Pixel Art clothes `variant14` (same as `variant05`), the Slice cut `sixStep`
  (same as `six`) and the Stripes stripe `variant10` (same as `variant08`).
  Options that still name one of them raise no error, but the avatar is drawn
  without that part: no icon, no clothes, no cut or no stripes. With one
  variant fewer, other seeds pick differently too: about a third of the Icons
  and Slice avatars and a quarter of the Pixel Art avatars change, and nearly
  every Stripes avatar shifts a little.
- **Tags:** A few variants follow the tag reference more closely. The skull
  graphics of Avataaars lose `mood:negative`, because a graphic carries no mood.
  The buns of Voxel Art lose `hairLength:short`, because a bun shows no length.
  The pigtails of Personas gain `hairLength:medium`. The sleepy eyes of Cats and
  Dogs count as `mood:positive`, and every mouth of Cats and Dogs is tagged
  `mood:positive`, so `tags: ['mood:positive']` keeps the mouths instead of
  dropping all of them.
- **Dogs:** The toy lies behind the tail and the body instead of in front of
  them, so a tail that swings to the right passes in front of it.
- **Schema:** Every definition references `@dicebear/schema` 3.0.0 in its
  `$schema` URL, and every definition validates against it. The definitions
  themselves did not change for this. Validation runs against the released
  `@dicebear/schema` 3.0.0.

### Fixed

- **Dogs:** With a dark mask (the `short` muzzle), the white of a blaze showed
  through the mask on both sides of the nose. The blaze now stops at the edge
  of the mask. The markup changes for every dog with that muzzle, about one in
  ten, and the picture for those whose blaze runs into the mask.
- **Big Smile:** Hair and skin share the color `#e2ba87`, so about 2 % of the
  avatars had hair in the color of the face. Hair now never takes the skin or
  background color, and skin never takes the background color. Avatars with
  `#e2ba87` skin pick their hair color from one color fewer, so about one in
  ten Big Smile avatars gets a different hair color.
- **Voxel Art:** Six hair colors sat so close to a skin tone that the hair
  blended into the face on about 9 % of the avatars. They now keep a distance
  of at least ΔE 15 to every skin tone: `#5a3825` is `#533629`, `#7b4a2d` is
  `#7a3307`, `#a56b46` is `#966951`, `#c98850` is `#c9853f`, `#d9b380` is
  `#eec985` and `#e8d4a8` is `#efe1a9`. Avatars with one of these hair colors
  keep their hair and only change its shade.
- **Open Peeps:** The hair color `#a55728` was almost the skin color
  `#ae5d29`. It is now `#ae5d29` itself, which the hair never takes on skin of
  that color, so some avatars with that skin get a different hair color.
- **Pixel Art and Pixel Art Neutral:** The mouth color `#d29985` hardly showed
  on medium skin tones. It is `#d7968d` now, a little pinker and at least ΔE 21
  away from every skin tone. Avatars that used it keep their mouth and only
  change its shade.

- **Notionists:** Two hair variants carried the wrong tags. `variant42` is a
  short quiff, not `hairLength:bald`, and `variant14` wears a cap, so it gains
  `headwear`. `tags: ['!headwear']` leaves it out now, and `hairLength:bald`
  no longer draws a quiff.
- **CI:** The optimize check runs the 11.x CLI
  (`dicebear optimize <file> --check`). The 10.x CLI it installed before
  rejects the 11.x definitions, so the check could not report anything.

## [11.0.0-rc.5] - 2026-11-24

### Changed

- **Cats and Dogs: a neck.** The shoulders no longer end in a flat top under
  the chin but rise into a neck behind the head, so a dog's head stops looking
  stacked on its body.
- **Cats: more depth.** Lighter whisker pads on either side of the mouth carry
  the whiskers, and the chest patch has the dog's softer tone.
- **Dogs: calmer shading.** The hanging ears are a lighter shade darker than
  the head, and the light brows of the `beard` muzzle cast no shadow.
- **Cameo, Gaze, Slice: smaller definitions.** The same avatars in fewer
  bytes: Slice drops from 104 to 98 KB, Gaze from 71 to 66 KB.
- **Cats and Dogs: sorted palettes.** The fur and collar colors are listed
  in order, like the palettes of every other style. Ordinary avatars stay
  the same, with `furColorOrder` or `collarColorOrder` set to `fixed` the
  colors come in the new order.
- **Cats:** the rings of a ringed tail start at its root. Figma has no dash
  offset, so the old offset got lost in DiceBear Studio and the rings sat
  elsewhere in Figma than in the style.

### Removed

- **Dogs:** the `underbite` mouth. Its two teeth fit only one muzzle and nose,
  so a seed that drew it draws another mouth now.

### Fixed

- **Cats:** the collar ends at the shoulders instead of reaching past the body
  on both sides.
- **Dogs:** every ear grows out of the head's outline without a notch or a
  gap, and its shadow ends along the curve of the head instead of in a point.
  `button`, `small` and `pompon` are redrawn: the button ear folds forward
  onto the face, the small ear has a round tip, and the poodle's curls fall
  from the crown in one cascade.
- **Dogs:** the tongue of `tongue` and `lolling` shows only below the lip
  instead of again between the lip and the nose.
- **Dogs:** the `bangs` end above the eyes instead of covering them, and the
  forehead's markings run on over the fringe.

## [11.0.0-rc.4] - 2026-11-23

### Added

- **`all()` and `get()` for JavaScript.** `all()` lists the names of every
  style and `get(name)` loads one definition, the same pair the Rust, Go, Dart
  and C# packages offer. `get()` is async: it imports a definition only when it
  runs, and bundlers give each one a chunk of its own, so the import alone adds
  almost nothing to a bundle. Importing a definition by its path stays the way
  to load a style known in advance.
- **Variant tags for the character styles.** 35 character styles tag their
  variants for mood, hair length, headwear, facial hair, eyewear, and
  accessory, so the `tags` option can filter them, for example
  `tags: ['hairLength:long', '!facialHair']`. The docs page "How DiceBear tags
  variants" describes each category.

### Changed

- **Dogs: rebuilt as mongrels.** The style keeps its name and its place next
  to Cats, but every part of it is new. It takes the cat's framing, with a big
  head and the body cut off at the chest, and gives every dog the same skull.
  Eight ears, six muzzles and a coat of dark and white markings combine
  freely, where nine breed heads sat on three body builds before. The muzzle
  is a part of its own in front of the face. Four scenes belong to the dogs
  alone, and some have a ball, a stick, a bone or a frisbee lying next to
  them. The components changed with the look: `head` and `chest` are gone,
  `ears`, `muzzle`, `blaze`, `hair` and `toy` are new, and `body`, `eyes`,
  `mouth`, `pattern` and `scene` have different variants. Options written for
  the Dogs of the release candidates no longer apply, and every seed draws a
  different dog.

### Fixed

- **Avataaars:** the natural unibrow draws in the dark, translucent color of
  the other eyebrows instead of a light gray that barely showed on the skin.
- **Cats:** a half-closed eye (`squint`, `sleepy`) no longer cuts a cap in the
  plain fur color out of a marking around it. The lid ends the eye at its line
  and leaves the patch or spot above it alone.
- **Big Ears:** the creator link leads to The Visual Team's Figma profile, as
  their own domain no longer belongs to them.

## [11.0.0-rc.3] - 2026-09-07

### Added

- **New style: Cats.** A cat sitting in front of a muted scene that paints
  the tile. Head, ears and face are one silhouette, shadows are clipped to
  the surface they fall on, and the tail wags when animated. CC0 1.0.
- **New style: Dogs.** The dog next to Cats, with the same scenes and
  shadows. Nine head families and three body builds set the breed, from
  beagle to pug and from a compact sitter to a Great Dane. CC0 1.0.

## [11.0.0-rc.2] - 2026-09-03

### Changed

- Every definition references `@dicebear/schema` 2.0.1 in its `$schema` URL.
- **Go:** The module path is `github.com/dicebear/styles/v11`, as Go requires
  for the new major version. `11.0.0-rc.1` still carried `/v10` and was not
  fetchable as a Go module. `scripts/version.sh` now refuses to tag while the
  module path and the version disagree.

## [11.0.0-rc.1] - 2026-09-01

### Added

- **Declarative animations.** The 19 animated styles now describe their motion
  as `animations` keyframe blocks in the definition (schema 1.6) instead of
  embedded CSS. Rendering stays opt-in through the core's `animation` option,
  paced by `animationSpeed`, and every block carries a name (`gaze` has `look`,
  `blink` and `hop`, `blobs` has `sway` and `wander`, and so on), so single
  animations can be picked by name. Static output is unchanged. Reading these
  definitions requires a core with schema 1.6 support.

### Removed

- **The CSS animation component.** The animated styles no longer ship the
  speed-variant component, so the `animationVariant` option and the
  `animation` tag are gone. Passing `animationVariant` to these styles renders
  the static avatar. Use `animation` and `animationSpeed` instead.

### Fixed

- **Notionists:** 24 hair variants no longer let a bold background show
  through between hair and head outline
  ([#2](https://github.com/dicebear/styles/issues/2)).

## [10.6.0] - 2026-08-26

## [10.6.0-rc.2] - 2026-08-26

### Added

- **New style: Cameo.** A head that has hair and a mouth but no eyes. Six head
  shapes, eleven hairs and seven mouths, all clipped to the head. One `shade`
  slot holds its alpha in the hex value, once dark and once light, so every
  shape exists in both tones. The style has no background color of its own.
  Static, hand-authored, CC0 1.0.
- **New style: Gaze.** A pastel body with a pair of eyes and nothing else.
  Eleven silhouettes, seven of them plain geometry, the rest a pill, a column,
  an egg and an arch. Eleven eye pairs, five eye spacings, and a small tilt
  and size change per seed. The eyes take whichever ink color contrasts with
  the body. When animated, they wander, they blink, and the body hops.
  Hand-authored, CC0 1.0.
- **New style: Marbles.** A small face on a colored marble. Three blurred
  ellipses shade the disc without a gradient definition: a second color, a
  pastel tint and a white bloom. Twenty tops cover hats, headphones, hair, a
  bow and an antenna. The face has nine eye sets, eleven mouths and a nose on
  three of four seeds, all at one ink weight. Static by design, it carries no
  animation component. Hand-authored, CC0 1.0.
- **New style: Shadows.** A bust as a filled silhouette, all of it in one ink
  on a pale ground. Six shoulder lines, five head shapes, and a hat or a
  hairstyle on three of four seeds. The top sits behind the head, so both
  merge into one outline. Eleven inks, ten backgrounds. Static, hand-authored,
  CC0 1.0.
- **New style: Slice.** One silhouette, cut into three to six horizontal bands
  and shifted sideways against each other. Ten shapes, sixteen cut patterns,
  and a tilt of up to 45 degrees. Each band carries a different amount of
  white over the body color, so the shape runs through one hue from light to
  dark. Static, hand-authored, CC0 1.0.
- **New style: Stack.** A balanced pile of stones. Eleven layouts set how many
  stones lie on each other and how far they lean, and each one squashes one of
  seven stone shapes to its own width and height, with one of six caps on top.
  Three tones, light, mid and deep, on a paper background. Static,
  hand-authored, CC0 1.0.

## [10.6.0-rc.1] - 2026-08-22

### Added

- **`DiceBear.Styles` on NuGet.** The definitions now reach .NET the way they
  reach the other ecosystems, through a package rather than a manual download:
  `dotnet add package DiceBear.Styles`, then `Style.Parse(Styles.Lorelei)`.
  Every style is embedded in the assembly and reachable as a property or by
  name through `Get`.

### Changed

- **`LICENSE.md` now covers the code as well.** It used to list the styles
  only, while the MIT license for the shims, the scripts and the manifests
  lived in file headers. Both parts are now in the file that every package
  manifest points at.
- **The npm package declares its license.** `package.json` carried no `license`
  field, so tooling reported the package as unlicensed. It now says
  `SEE LICENSE IN LICENSE.md`.

### Fixed

- **Voxel Art: several rendering errors.** Stray light and dark edges no
  longer cut across hair and faces, shadows stay on the surface that catches
  them instead of falling on the background, and arms and hands are no longer
  buried under clothing. A few shapes look slightly different as a result,
  which is part of the fix.
- **Voxel Bot: the shadow below the torso.** It ran the full width of the body
  and fell onto the background between and beside the legs. Now it lands only
  on the legs themselves.

## [10.5.0] - 2026-08-16

## [10.5.0-rc.1] - 2026-08-15

### Added

- **New style: Cutouts.** Faces assembled from torn craft paper. The two eyes
  never match on purpose, six head silhouettes place their own hair, brows
  and features, and every scrap casts the same soft drop shadow. The accent
  palettes are curated darker than every face color, so mouths and noses
  stay readable on any head. Hand-authored, CC0 1.0.
- **New style: Line Face.** A calm face drawn with a few brush strokes
  directly on the background, in the spirit of one-line portraits. Eight eye
  pairs, six noses and eight mouths, each a single clean stroke, and the
  mouth settles into one of three tilts per seed. Hand-authored, CC0 1.0.
- **New style: Patchwork.** A quilt laid from traditional blocks such as
  pinwheel, flying geese, rail fence and clamshells. Each avatar picks two
  of the 18 blocks and repeats them as diagonal twins rotated by 180
  degrees, so every quilt comes out point-symmetric. All shapes share one
  grid, which lets neighbouring blocks meet flush at the seams.
  Hand-authored, CC0 1.0.

### Changed

- **Nine styles now expose the dark color they draw with.** Adventurer,
  Adventurer Neutral, Croodles, Croodles Neutral, Lorelei, Notionists,
  Notionists Neutral, Open Peeps and Toon Head painted that color into the
  artwork, where no render option could reach it. Each style names the new
  group after the job the color does there:

  - `ink` carries the whole drawing, outlines and filled masses alike. Seven
    styles use it: Adventurer, Adventurer Neutral, Croodles, Croodles Neutral,
    Notionists, Notionists Neutral and Open Peeps.
  - `outline` is only the head and ear contour, which is why Lorelei uses that
    name. Every feature there already had a group of its own.
  - `stroke` is a real SVG stroke rather than a filled path. Toon Head is the
    only style drawn that way.

  Five of the nine gained more than that one group. Adventurer and Adventurer
  Neutral split the face into `eyes`, `sclera`, `lips`, `teeth`, `tongue`,
  `throat`, `uvula` and `glasses`, and Adventurer adds `earrings` on top.
  Croodles gained `facialHair` for the beard and moustache. Notionists had no
  color groups at all before and now carries `ink` and `paper`, where the paper
  is the body the ink sits on rather than the canvas behind the figure.
  Notionists Neutral gains the same two next to the background it already had.

  Existing avatars keep their look. Every group defaults to the value the
  artwork already used, no palette changed, and no variant, probability or seed
  behaves differently. The SVG is not byte-identical to the previous release,
  because a literal `black` now resolves to `#000000` and separating the groups
  re-exported some path data. Those differences sit on the edges of eyebrows
  and eyes and stay under one percent of the pixels in a 300 px render. Only a
  raster cache that compares bytes will notice.

## [10.4.0] - 2026-08-09

### Added

- **New style: Voxel Bot.** The robot sibling of Voxel Art, built on the same
  voxel projection: a pastel shell, a dark faceplate with glowing LED eyes
  and mouth, gripper hands, chest panels from heart to cassette slot, and
  antennas from a radar dish to a siren. The LED color never repeats the
  shell color. When animated, the eyes power off briefly, the upper body
  jolts up by one voxel, and the head extends one more off the neck.
  Hand-authored, CC0 1.0.
- **New style: Voxel Art.** A chibi character built from voxels, seen almost
  head-on with the depth receding up and to the right. 76 variants across ten
  components, from a deep long-hair pool over animal-ear hoods to outfits with
  checkered jackets and dresses. When animated, the eyes blink and the upper
  body jolts up by one voxel while the feet stay planted. Hand-authored,
  CC0 1.0.

## [10.3.0] - 2026-08-01

### Changed

- **Moods, Landscape, Clay, Critters:** Renamed five variants whose names read
  as something else out of context. In `moods`, `face: hex` is now `hexagon`,
  which is also what `disco` and `shape-grid` call that shape. In `landscape`,
  `orb: halo` is now `glow`. The crossed and diverging eyes now say which way
  the pupils point instead of borrowing clinical terms: `clay` `eyes: cross`
  and `eyes: walleyed` became `inward` and `outward`, and `critters`
  `eyes: crossEyed` became `inward`. All four styles are release candidates and
  no stable release ever shipped the old names. Because the variant pool is
  drawn in alphabetical order, the rename moves these variants within their
  pool, so a seed in one of these styles can render differently than it did in
  the previous release candidate.

## [10.3.0-rc.3] - 2026-07-31

### Added

- **New style: Clay.** A hand-molded plasticine creature on a warm paper
  backdrop. Fourteen wobbly silhouettes with googly eyes and carved mouths,
  most seeds with a pinched top or a stamped belly mark. When animated, the
  body squashes gently and the pupils wobble. Hand-authored, CC0 1.0.

## [10.3.0-rc.2] - 2026-07-31

### Added

- **New style: Weave.** A woven tartan pattern: two to three translucent
  bands per axis over a light tinted tile, with the band colors repeating
  across both axes and a fine accent line per axis. Diagonal on most seeds,
  straight on the rest. Band positions are continuous, so two seeds
  practically never share a design. Static by design, it carries no
  animation component. Hand-authored, CC0 1.0.
- **Opt-in animation.** All new styles below, as well as Shapes, Glass, Thumbs,
  and Initial Face, carry an `animation` component. By default (`none`) they
  render fully static. The `animationVariant` render option selects a speed from
  `fastest` to `slowest`. A static avatar next to an animated one stays static,
  browsers without CSS `:has()` support show the static image, and the
  animations respect `prefers-reduced-motion`.
- **Animation tag.** The animated variants carry the bare `animation` variant
  tag, so the `tags` render option can switch the animation on (`animation`, at
  a random speed per seed) or keep it off (`!animation`). The static default
  variant carries no tag.
- **New style: Moods.** A lovable character face for product UIs: a big pastel
  face shape on a deep background, drawn with the shared depth system (cast
  shadow, light and dark rims). Nine silhouettes, sixteen eye sets (every open
  eye a white eyeball with an ink pupil), and fifteen thick rounded mouths,
  plus blush cheeks on half the seeds. The smiling variants have higher
  weights. When animated, it blinks. Hand-authored, CC0 1.0.
- **New style: Critters.** A small bug-like creature in shaded pastel on a deep
  background: fourteen bodies, nineteen eye sets, nineteen mouths, and usually
  an attachment in a second pastel. When animated, it bobs, blinks, and its
  horns sway. Hand-authored, CC0 1.0.
- **New style: Sprouts.** A potted plant with the face on the pot: twelve
  plants, seven pot shapes, and the Critters face set. When animated, the plant
  sways and the face blinks. Hand-authored, CC0 1.0.
- **New style: Loops.** A truchet pattern: quarter-circle arc tiles on a 3x3
  grid join into meandering paths. The pattern is tone-in-tone with the
  background by default, `patternVariant` switches to plain white or black. When
  animated, the tiles quarter-turn and keep reconfiguring the pattern.
  Hand-authored, CC0 1.0.
- **New style: Pixelbot.** An AI-bot face on a 12x12 LED panel. Unlit cells stay
  dark, lit pixels draw the face: seven eye sets and five mouths, nine glow
  colors, ten dark backgrounds. With animation enabled, the eyes blink row by
  row, the mouths widen, and every pixel switches hard like a real LED.
  Hand-authored, CC0 1.0.
- **New style: Squircles.** A depth stack of three to five nested superellipses.
  Opacity rises toward the center, each layer is jittered and rotated, and a
  small accent squircle appears on most seeds. Hand-authored, CC0 1.0.
- **New style: Blobs.** Two to four layered organic forms in white or black over
  a strong background color. Compositions range from calm concentric stacks to
  off-center clusters. Hand-authored, CC0 1.0.
- **New style: Constellation.** A constellation over a deep night sky, drawn
  from real star data, plus a per-seed star field, an occasional shooting star,
  and two rare easter eggs. Hand-authored, CC0 1.0.
- **New style: Landscape.** An abstract layered landscape: four hill bands, an
  optional sun or moon, and curated nature palettes that keep every random
  combination harmonious. Hand-authored, CC0 1.0.
- **New style: Planets.** A single planet over deep space with ten surface
  variants, an optional ring, moons, and a random star field. `shadeVariant`
  switches to a crisp two-tone shading. Hand-authored, CC0 1.0.
- **New style: Waves.** Three to six translucent wave bands over a saturated
  background color, freely rotated per seed. `rotationVariant` locks the
  direction. Hand-authored, CC0 1.0.

### Removed

- **Variant tags.** The tags introduced in 10.3.0-rc.1 moved to the
  `feat/variant-tags` branch and are not part of this release. The schema
  references stay at `@dicebear/schema` 1.3.0.

## [10.3.0-rc.1] - 2026-06-21

### Added

- **Variant tags.** The character styles now describe their variants with tags,
  so the DiceBear `tags` render option can filter the variant pool (for example,
  keep only `mood:happy` mouths, or drop facial hair with `!facialHair`). The
  shared set covers `mood`, `hairLength`, `hairStyle`, `headwear`, `facialHair`,
  `eyewear`, and `accessory`. The abstract styles carry no tags. This needs
  `@dicebear/schema` 1.3.0, and every definition's `$schema` reference now
  points to it.

### Fixed

- Re-exported the `glasses` in adventurer-neutral, the `hair` in big-smile, and
  the `mouth` in croodles and croodles-neutral. This shortens overlong
  coordinate decimals in the exported paths, for example `42.1899` becomes
  `42.19`.

## [10.2.0] - 2026-06-08

### Added

- **Dart:** The styles are now available as a `dicebear_styles` package on
  pub.dev. The Dart shim landed after the `v10.2.0` tag, so the pub.dev release
  of this version came from a later commit. Dart has no compile-time file
  embedding, so `scripts/build.sh` generates one library per style with the raw
  JSON as a string constant (e.g. `package:dicebear_styles/adventurer.dart`); a
  compiled app only embeds the styles it imports. The umbrella library
  `dicebear_styles.dart` re-exports every style and adds `get(name)` and `all`,
  so the Dart, Rust and Go shims share one API. Each generated file credits its
  style's artist and license. The generated `lib/` is git-ignored (like the npm
  `dist/`) and built fresh by the test and publish workflows;
  `tool/check_parity.dart` proves in CI that every embedded constant is
  byte-identical to its `src/*.json` source.
- **Go:** The styles are now available as a Go module
  (`github.com/dicebear/styles/v10`). Each style is embedded and exposed as an
  exported `string` variable and via `Get(name)`/`All()`. Generated by
  `scripts/build.sh` alongside the Rust shim.

### Changed

- **Rust (breaking):** Renamed `enabled()` to `all()`, so the Rust and Go shims
  share one API (`<Style>` constant/variable + `get(name)` + `all()`/`All()`).
  We normally follow [Semantic Versioning](https://semver.org/) strictly, which
  would make this a major bump. We make a one-time exception here: the crate had
  only just been uploaded to crates.io and was never promoted or officially
  announced, so it had no real-world users to break. Renaming now (before
  adoption) buys a clean, cross-language API rather than carrying a misnamed
  function (or a deprecated alias) forever.

## [10.1.0] - 2026-06-03

### Added

- **Rust distribution:** A `dicebear-styles` crate is now published to
  crates.io, alongside the existing npm, Composer, and PyPI distributions. It
  embeds the same JSON style definitions via `include_str!`, gated behind one
  Cargo feature per style, and exposes each as a `&'static str` constant plus
  `get(name)`/`enabled()` lookup helpers.

### Changed

- **Schema:** All style definitions now reference `@dicebear/schema@1.1.0`
  (previously `1.0.0`).

### Fixed

- **Lorelei:** The `mouth` is now visible through `beard` variants. The masking
  group overlaying the mouth on beards was rendered at `0` opacity (fully
  hidden) and is now at `0.4`, matching the intended design.
- **Rings:** Now uses the default `shape-rendering` instead of `crispEdges`, so
  the rings render with smooth anti-aliased edges.
- **Packaging:** The published packages now reference `LICENSE.md` in the
  `package.json` `files` field, so the license is included in the npm tarball.

## [10.1.0-rc.1] - 2026-05-31

### Added

- **Python distribution:** A `dicebear-styles` package is now published to PyPI,
  alongside the existing npm and Composer distributions, exposing the same JSON
  style definitions to Python consumers.

## [10.0.0] - 2026-05-27

See the
[v10.0.0 release notes](https://github.com/dicebear/dicebear/releases/tag/v10.0.0).

### Added

- **6 new avatar styles:** Disco, Glyphs, Initial Face, Shape Grid, Stripes, and
  Triangles.
- **Composer distribution:** Style definitions are now published to Packagist so
  the PHP library can consume them.

### Changed

- Each avatar style is now stored as a JSON definition file (built to a minified
  `*.min.json`) instead of TypeScript/JavaScript code, separating licensing and
  artwork concerns from implementation.

[Unreleased]: https://github.com/dicebear/styles/compare/v11.2.0...HEAD
[11.2.0]: https://github.com/dicebear/styles/compare/v11.1.0...v11.2.0
[11.1.0]: https://github.com/dicebear/styles/compare/v11.1.0-rc.2...v11.1.0
[11.1.0-rc.2]: https://github.com/dicebear/styles/compare/v11.1.0-rc.1...v11.1.0-rc.2
[11.1.0-rc.1]: https://github.com/dicebear/styles/compare/v11.0.0...v11.1.0-rc.1
[11.0.0]: https://github.com/dicebear/styles/compare/v11.0.0-rc.5...v11.0.0
[11.0.0-rc.5]: https://github.com/dicebear/styles/compare/v11.0.0-rc.4...v11.0.0-rc.5
[11.0.0-rc.4]: https://github.com/dicebear/styles/compare/v11.0.0-rc.3...v11.0.0-rc.4
[11.0.0-rc.3]: https://github.com/dicebear/styles/compare/v11.0.0-rc.2...v11.0.0-rc.3
[11.0.0-rc.2]: https://github.com/dicebear/styles/compare/v11.0.0-rc.1...v11.0.0-rc.2
[11.0.0-rc.1]: https://github.com/dicebear/styles/compare/v10.6.0...v11.0.0-rc.1
[10.6.0]: https://github.com/dicebear/styles/compare/v10.6.0-rc.2...v10.6.0
[10.6.0-rc.2]: https://github.com/dicebear/styles/compare/v10.6.0-rc.1...v10.6.0-rc.2
[10.6.0-rc.1]: https://github.com/dicebear/styles/compare/v10.5.0...v10.6.0-rc.1
[10.5.0]: https://github.com/dicebear/styles/compare/v10.5.0-rc.1...v10.5.0
[10.5.0-rc.1]: https://github.com/dicebear/styles/compare/v10.4.0...v10.5.0-rc.1
[10.4.0]: https://github.com/dicebear/styles/compare/v10.3.0...v10.4.0
[10.3.0]: https://github.com/dicebear/styles/compare/v10.3.0-rc.3...v10.3.0
[10.3.0-rc.3]: https://github.com/dicebear/styles/compare/v10.3.0-rc.2...v10.3.0-rc.3
[10.3.0-rc.2]: https://github.com/dicebear/styles/compare/v10.3.0-rc.1...v10.3.0-rc.2
[10.3.0-rc.1]: https://github.com/dicebear/styles/compare/v10.2.0...v10.3.0-rc.1
[10.2.0]: https://github.com/dicebear/styles/compare/v10.1.0...v10.2.0
[10.1.0]: https://github.com/dicebear/styles/compare/v10.1.0-rc.1...v10.1.0
[10.1.0-rc.1]: https://github.com/dicebear/styles/compare/v10.0.0...v10.1.0-rc.1
[10.0.0]: https://github.com/dicebear/styles/releases/tag/v10.0.0
