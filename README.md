# Ancient Heroes

A bright anime-fantasy adventure that runs in the browser. Pick a hero, explore an open island of meadows, forests and coasts, fight monsters, hatch pets and take on the Coral Titan world boss.

## Play

Open `index.html` in Chrome or Edge, or serve the folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Jobs

- **Swordsman**: sturdy blade fighter up close. Thunder Slam, Whirlwind, Rally.
- **Gunner**: long-range sharpshooter with a rifle. Bullet Storm (8 quick shots), Grenade, Second Wind.
- **Assassin**: very fast dagger fighter with high critical chance. Shadow Strike (blinks behind a foe for a guaranteed 6x critical), Blade Flurry, Vanish.
- **Wizard**: strong spells from afar. Meteor Storm, Frost Nova, Mana Shield.
- **Priest**: holy healer. Holy Light (heals half your health and strikes nearby foes), Judgment, Blessing.

## Female or male

Choose Female or Male when you pick your hero, or switch any time in the Wardrobe. The female hero is a licensed anime VRM, about six to seven heads tall; the male hero, Kiri, is a VRoid model at `assets/v/hero-male.vrm` (if that file is missing, male heroes use the female body with a broader build). Each class recolours the model's own hair and clothes and holds its class weapon in the fist. Pets stay small and round. A VRM you load from the Wardrobe replaces the built-in hero. Idle and walk are posed by the game on the VRM skeleton.

## Weapons and armor

Open the **Gear** tab to see what you wear. Monsters sometimes drop a weapon or armor (farther zones drop better), and the world boss always drops something Epic or better. Items come in four rarities: Common, Rare, Epic and Legendary.

- **Weapons** raise attack; Epic and Legendary also add critical chance. Rarer weapons glow in their rarity colour in your hero's hand.
- **Armor** raises health and reduces damage taken.
- Compare items in your bag, equip them, sell them for gold, or **enhance** your equipped gear from +1 to +10 with gold.

## Skill moves

Every skill has its own move, and its damage lands when the move connects: the Swordsman leaps onto the target and smashes down, the Gunner braces and fires a volley or throws a grenade, the Assassin dashes past a foe and stabs down from the air, the Wizard channels meteors or slams the staff, and the Priest floats up in holy light.

## Hair and clothes colours

In the Wardrobe, pick a hair colour, a top colour and a bottoms colour. The striped swatch goes back to the class colours. Your choice is saved in your browser and other players see it.

## Your own VRoid hero

Make a character in VRoid Studio (free), choose **Export → Export as VRM**, then in the game open **Wardrobe → Load .vrm file**. Your model replaces the built-in hero, keeps your class weapon, and is animated by the game. It is saved in your browser on that device.

## Townsfolk

Five NPCs live around the harbor crossroads: **Elder Mira** (quests and story), **Coach Rin** (Training), **Brann the Smith** (Gear), **Pip the Pet Keeper** (Pets) and **Lumi the Tailor** (Wardrobe). Click one to walk over and talk, or press **F** (or the Talk button) when close; **Esc** closes the chat. Each speaks with your real numbers (gold, pearls, bag, next outfit) and opens their camp tab. They turn to face you, make the odd remark, and show a gold **!** when they have something for you.

## Highcrown Castle

A walled castle stands northeast of the harbor, with a main gate to the south and a side gate facing town. It is a safe zone, and you can walk through all of it: the great hall and throne room, the courtyard, the training yard and the market. Walls and roofs turn see-through when they would hide you.

- **Quest givers:** King Aldric (throne), Captain Isolde (yard) and Sage Orin (library). Each has three quests, and the last one repeats. Hand quests in face to face; up to three can run beside the main quest.
- **Shops:** Garrick's Armoury (four weapons and armor pieces, new every ten minutes), Willow's Apothecary (healing draughts, tonics of might and fortune) and Madame Quill's Treasury (pearls and relic chests).
- **Healing draughts:** press **4** or tap the potion button.
- Isolde, Orin, Guard Tomas and Elsie wander the grounds.

## Quests

A guided chain of 15 quests (top left), handed out by Elder Mira, walks new players through the game in order: meet the Elder, leave the harbor, first hunt, buy an upgrade, use a skill, equip gear, hatch a pet, then Whisper Woods, the Coral Titan, Ember Ridge and Starfall Coast. Each pays gold or pearls. **Go** walks you to the quest spot (and turns on Auto hunt for hunting quests); the minimap shows a gold star, or an arrow when the spot is off the map. After the chain, a repeatable monster hunt pays more as you level.

## Controls

WASD, the arrow keys, or the on-screen joystick to move. Click where you want to go. Drag to turn the camera, mouse wheel to zoom. The skill wheel holds the basic attack, three skills (keys 1, 2, 3 or Space), auto hunt, and a dodge. Enter to chat. A line starting with `/recruit` is tagged as a recruit message.

The round portrait shows your level, name, and power. The slim green bar is health. Skill buttons sweep a cooldown. Yellow and orange numbers are damage you deal, green is healing, and red is damage you take.

## Notes

- Built with three.js r147 and @pixiv/three-vrm 1.0.6, loaded from jsDelivr. Fonts are Cinzel, Philosopher, Outfit and Nunito from Google Fonts (SIL Open Font License).
- Hosted as a plain web page, the game plays solo. Multiplayer, chat, the shared world boss and the leaderboard use Claude artifact features and only work in the Claude-hosted version.
- Nature props, weapons, and the harbor village (Fantasy Town Kit) are by Kenney (CC0). Rounder trees, bushes, rocks and flowers in `assets/q/` are from Quaternius's Ultimate Nature Pack (CC0). See `assets/*/License.txt`. Grass, the dirt path, sky, monsters, house banners, and effects are original. A few accent trees are still procedural.
- `assets/v/hero.vrm` is pixiv's VRM sample model (c) 2022 pixiv Inc. It is the default hero for every class. Its VRM 1.0 license allows redistribution and modification. See `assets/v/LICENSE.txt`.

## Deploy on Render

`render.yaml` sets this up as a Render static site named `ancient-heroes`: on Render choose **New → Blueprint** and pick the `Ancient_Heroes` repository.
