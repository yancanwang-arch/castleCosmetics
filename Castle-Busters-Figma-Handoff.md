# Castle Busters · Castle Cosmetics
## Codex handoff for Figma Design

23 December 2026 · Current direction — Option A · Discuss in Chinese, keep player-facing UI in English.

**[Open the live Castle Cosmetics prototype on GitHub Pages](https://yancanwang-arch.github.io/castleCosmetics/Castle-Cosmetics-Swipe.html)**

**Goal** — Build editable screens with the existing game Library. Review the interaction design with the owner first. **Wait for the owner to approve all interaction designs before creating any native prototype connections.** Approval of Option A covers the switch placement only.

### First action in the receiving session

1. Open the live prototype linked above in a browser. Try All → Base → preview an owned item and a locked item, inspect Sets → Snowfall Citadel, then test Shuffle Look → Shuffle Again → OFF and Shuffle Look → Keep Look. If the site is unavailable, open `Castle-Cosmetics-Swipe.html` from the repository root locally. The ZIP is optional.
2. Check the actual Figma tools in this session. The owner reports enabling canvas editing. Verify the connected identity, target access, availability of `use_figma` or equivalent native writes and support for prototype interactions. A successful account lookup alone does not establish write access. Report any specific missing capability.
3. Locate the two links below in the owner's message or project. Ask together for missing links only. Neither URL was supplied when this brief was prepared.
   - **Source** — Castle Busters Figma Library file URL or relevant component page links. Treat the source as read-only.
   - **Destination** — editable Figma Design file URL and target page, if designated. Work in a dedicated Cosmetics area. Preserve existing work.
4. Inspect the Library and an existing Castle screen if available. Inventory the actual component names, keys, variants, tokens, fonts, art assets and gaps. After the owner requests implementation, verify a linked instance in the destination and build the All screen first. Return a screenshot and a Figma frame link for review. Do not publish changes to the Library.
5. Where accessible, consult `01-projects/castle-busters/castle-cosmetics-decoration-framework.md`. This original Obsidian document was not verified for this handoff. Flag discrepancies with later owner decisions before changing behavior.

## Design baseline

Use the Library for visual styling, assets and layout conventions. Use the decisions below for interaction intent. The HTML and PDF are reference prototypes. Their demo inventory, hard-coded links, sampled sounds and image crops are illustrative. Reuse component instances and variables wherever possible. Keep editable text, nested instances and real layout constraints. Use original artwork for the castle and item icons. Do not flatten the UI into screenshots. Label missing assets and local substitutes clearly.

- Landscape. Reference canvas 1672 × 941, approximately 16:9. Match the game's existing frame size if different. In inventory views the castle occupies the left half, the item panel the right. Sets uses a wider scene with a lower carousel.
- Retain the resource bar and Home. Bottom global navigation is **Building | Upgrading | Foundations | Cosmetics**. Highlight Cosmetics. Preserve existing destinations if available. The demo's Home shortcut to Sets is a placeholder.
- **Option A is final** — place **Shuffle Look** with ON / OFF immediately left of Home in the top-right header. Maintain that location across All, Sets, categories, level detail and shuffle states. Move counts, collection progress and level status into the content panel. Check Snowfall Citadel and Victory Sound for collisions.
- In the HTML, an internal array lists Sets first. The visible order is **All first, Sets second**. Pin these two tabs. Horizontally scroll the remaining tabs with a visible continuation cue. Reference windows show four categories at a time. Avoid shrinking all tabs into one strip.
- Use this visible order throughout. **All → Sets → Base → Trim → Roofline → Banners → Windows → Accessories → Trails → Familiars → Effects → Menu Music → Battle Music → Victory Sound.** Base includes wheels. Never label it “Base + Wheels”. No Castle or Audio parent tab.

## Behavior to preserve

| Surface | Player action and result |
|---|---|
| All | Default view. Show only owned items across categories. Count each owned item once. An owned item may have higher locked levels. |
| Category | Show both owned and unowned items by set. Let players select locked cards and preview the result. Keep Equip disabled for locked selections. |
| Ordinary item | From All, a category or Set Items, select a card to preview in place. Keep the list visible. Equip commits the owned selection. Clear Preview restores the previous equipped look. No separate detail page. |
| Sets | Select a theme to preview its full look and progress. View Items opens its collection grid. Equip Owned applies owned pieces only. Preserve existing choices in missing slots and exclude locked levels. |
| Familiars and Effects | Only these have level detail screens. Show owned level on cards, distinguish owned and previewed levels, and allow every level to be previewed. Disable Equip above the owned level. Back returns to the originating list. Set Items opens the corresponding theme. |
| Music and sound | Keep the three separate tabs. Use inline listening and selection controls. Audio production is outside the current design task. |

Keep **selected**, **previewed**, **equipped**, **owned** and **locked** distinct. Model ownership separately from the active preview. Mark equipped cards with a check. Use the game's selection treatment for previews and a visible lock for unavailable items. No “View Locked” gate. A preview must not overwrite equipment.

### Levels and content

- Familiars — Lv. 1 Intro, Lv. 2 Victory, Lv. 3 Battle. Drake gets angry when the castle is hit. When the player attacks, Drake stays on the tower and cheers. He never charges, attacks or deals damage.
- Effects — Lv. 1 Idle, Lv. 2 Battle, Lv. 3 Victory. The sample Glow reacts to hits. Frost Bloom uses snow and plum blossoms.
- Sample sets — Forest Crown, Frost Keep, Ember Peak and Snowfall Citadel. The last is the Chinese winter theme with vermilion architecture, snowy upturned eaves, lanterns, Rui and Frost Bloom. It has nine visual categories and no audio entries.
- Demo counts — 27 owned items across 45 entries. Forest Crown 11/16, Frost Keep 6/16, Ember Peak 2/16, Snowfall Citadel 10/13. Collection progress counts unlocked levels individually. The All grid counts distinct items. Keep these as test fixtures pending live data.

### Shuffle Look

1. OFF is manual mode. On switching ON, remember the equipped look and the origin. Preview a combination from owned items across sets.
2. Randomize **Base, Trim, Roofline, Banners, Windows, Accessories and Trails** only. Keep Familiars, Effects and all audio unchanged. Show all seven picks with their slot and item names.
3. **Shuffle Again** previews another combination. Avoid an immediate identical result where alternatives exist. **OFF** cancels the preview and restores the original manual look.
4. **Keep Look** commits the seven pieces and switches OFF. Show My Look with Equipped and Done. Done returns to All. The HTML demonstrates session behavior only.
5. For the later Figma prototype, use distinct prepared mixes if native randomness is impractical. Document any simulation. Confirm the empty-slot rule if production data includes a slot with no owned items. Suggested fallback is to keep that slot unchanged.

## Production sequence

**Design pass** — Reuse Library components. Record the source component and any local exceptions for each tab, button, card, level selector, lock, check, set tile and switch. Build All, Sets, Set Items, category templates, inline preview, two level details and shuffle states. Use variants to avoid duplicating every state. Include Snowfall Citadel and a standard theme to test visual fit.

**Interaction review** — Present the state changes with frame links and screenshots. Test long labels, locked previews, partial ownership, active tab visibility, mixed themes and back destinations. Agree how manual edits during a shuffle preview should behave and where the surrounding game's Home and global tabs lead if those screens are unavailable. Keep all prototype links pending until the owner confirms the interaction designs.

**After explicit approval** — Connect native Figma interactions on a playable page. Set Cosmetics / All as the starting point unless the existing Castle entry is included. Wire horizontal browsing, navigation, preview, clear, equip, level switching, set actions and shuffle. Use variables or variants where supported. Verify in Present mode. Report working paths, simulated behavior, missing assets and links to the design and prototype.

## Reference and acceptance checklist

The optional ZIP includes this brief, the runnable HTML, the English overview, `inventory.csv`, and 33 review images keyed by the original PDF page. See `screens/index.csv` for file names and HTML states. Page numbers below refer to `Castle-Cosmetics-Flow.pdf` version 6. Its 1,095 pages cover 365 states across three tab positions. The full PDF is unnecessary for normal review.

| Check | Source pages | Pass condition |
|---|---|---|
| Entry and scrolling | 5, 370, 735 | All precedes Sets, both stay accessible, last audio tab is reachable. |
| Owned Base | 9, 247, 250 | Jade Chassis previews inline and equips. Clear cancels before commit. |
| Locked Base | 9, 188 | Fire Wheels previews with disabled Equip. No change to saved equipment. |
| Sets | 1, 2, 109, 184, 243, 244 | Partial sets show progress. Chinese set has nine slots and no audio. |
| Familiar | 6, 60, 63, 331 | Drake Lv. 2 can equip. Lv. 3 can preview only. |
| Effect | 8, 80, 83 | Glow Lv. 1 can equip. Higher levels preview without changing ownership. |
| Audio | 15–17, 96 | Each category is accessible without opening a detail page. |
| Shuffle | 360, 362, 361 | Test ON → Again → OFF and separately ON → Keep Look → Done. Verify all excluded slots. |

Start with the Library audit and the editable All screen when authorized. Preserve the existing decisions unless the owner revises them.
