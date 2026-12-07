# Drawing Skill · Install & Examples

[← README](../README.md) · [Styles](STYLES.md) · [Principles](PRINCIPLES.md) · [Usage](USAGE.md) · [Gallery](GALLERY.md) · [GIFs](GIFS.md)

## Install

Clone into your AI coding agent's skills directory (such as `~/.gemini/config/skills/drawing-skill`, `.agents/skills/drawing-skill`, or `~/.claude/skills/drawing-skill`) and install the two Python dependencies:

```bash
git clone https://github.com/tamaproject360/drawing-skill.git ~/.gemini/config/skills/drawing-skill
pip install -r ~/.gemini/config/skills/drawing-skill/requirements.txt   # numpy, Pillow
```

On Windows PowerShell:

```powershell
git clone https://github.com/tamaproject360/drawing-skill.git "$HOME\.gemini\config\skills\drawing-skill"
pip install -r "$HOME\.gemini\config\skills\drawing-skill\requirements.txt"
```

Note: use `python` on Windows or `python3` on macOS/Linux depending on your Python installation.

Titles and notes need a CJK font when rendering CJK characters. macOS Kaiti/Songti, Linux Noto CJK, and Windows KaiTi/SimSun are found automatically; you can also set `INKPAINT_FONT=/path/to/font`. Many styles also look for common Latin system fonts (a sans, a rounded bold, a script, and a handwriting face, via `core.latin_font`); override any of them with `INKPAINT_FONT_<STYLE>`, e.g. `INKPAINT_FONT_HAND`. (The `INKPAINT_FONT*` environment variable names are preserved for backward compatibility with all modules in `lib/`.) No font files are bundled.

## Python API Quick Start

```python
import sys; sys.path.insert(0, "lib")

# ink wash
from inkpaint import Painting
p = Painting(1920, 1080, seed=7); p.paper()
far = p.ridge(560, peaks=[(420, 150, 330), (1650, 110, 260)]); p.wash(far, dens=0.16, decay=170, mist_y=700)
main = p.peak(1130, 252, shoulders=[(1380, 70, 90)]); p.wash(main, dens=0.46, decay=240, mist_y=920)
p.cun(main, 530, 1730, shadow_x=1130); p.trails(main, (1130, 252), n=16, red_index=7)
p.mist(960, 70, 0.8); p.sun(1500, 190, 46); p.save("ink.png")

# watercolour
from watercolor import Watercolor, hexc
from core import blob_pts
w = Watercolor(1920, 1080, seed=1); w.paper()
w.gradient_wash(0, 540, top=hexc('#8fb0cf'), bottom=hexc('#f2cfae'))
leaf = w.shape(blob_pts(900, 760, 260, 90, rough=0.1), soft=2.5)
w.glaze(leaf, hexc('#a9c46b'), 0.75, edge=0.55, gran=0.35, bloom=1); w.save("watercolour.png")

# paper collage
from papercut import Collage
c = Collage(1920, 1080, seed=2); c.background('#232d66', texture='kraft')
c.piece(mask=c.circle_mask(1360, 300, 150), colour='#f6d77a', texture='crayon')
c.face(1360, 310, 128, mood='sleep'); c.save("collage.png")
```

## Example Commands

Every style has at least one complete example script. Adding `--stages stages/` writes the step-by-step snapshots (`00_*.png` ... `final.png`). Replace `python3` with `python` on Windows if needed:

```bash
python3 examples/bawansiqian.py         out.png --stages stages/   # Ink wash: Many Paths, One Summit
python3 examples/moon_river.py          out.png                    # Ink wash: One Moon in Ten Thousand Rivers
python3 examples/watercolor_autumn.py   out.png                    # Watercolour: Autumn Lake
python3 examples/watercolor_washes.py   out.png --layout cover     # Watercolour: Washes (--layout bill, --seed N for variants)
python3 examples/papercut_balloons.py   out.png                    # Paper collage: Balloon Day
python3 examples/colorpencil_dessert.py out.png                    # Coloured pencil: Afternoon Dessert
python3 examples/anime_summer.py        out.png                    # Anime: Summer Sky
python3 examples/editorial_ideas.py     out.png                    # Editorial: Growing Ideas
python3 examples/oil_wheatfield.py      out.png                    # Impasto oil: Swirling Sky over the Wheat Field
python3 examples/ukiyoe_fuji.py         out.png                    # Ukiyo-e: Fuji at Dawn
python3 examples/pixel_rainy_cafe.py    out.png                    # Pixel art: Rainy Night Cafe
python3 examples/clay_lighthouse.py     out.png                    # Stop-motion clay: Lighthouse Island
python3 examples/cyanotype_botanicals.py out.png                   # Cyanotype: Sun-Print Botanicals
python3 examples/stitch_sampler.py      out.png                    # Cross-stitch: Home Sampler
python3 examples/panel_radio.py         out.png                    # Vintage instrument panel: Aurora 64 Radio
python3 examples/sticker_market.py      out.png                    # Sticker collage x receipt: Weekend Market
python3 examples/notebook_brewing.py    out.png                    # Lab notebook x stickers: Coffee Brewing Experiment
python3 examples/chalk_lesson.py        out.png                    # Chalkboard: Why Is the Sky Blue?
python3 examples/cyberpunk_neon_street.py out.png                  # Cyberpunk: Neon District
python3 examples/cartoon_toaster.py     out.png                    # Hand-drawn cartoon: Good Morning, Toast
python3 examples/isometric_weather_island.py out.png               # Isometric 2.5D: Island Weather Station
python3 examples/lineart_paper_plane.py out.png                    # Continuous line art: From Window to Window
python3 examples/soft3d_rise.py         out.png                    # Soft 3D: Rise
python3 examples/morph_water_cycle.py   out.png                    # Shape morph: A Drop's Round Trip
python3 examples/newscollage_curiosity.py out.png                  # Newspaper collage: Curiosity Weekly
python3 examples/aurora_morning.py      out.png                    # Aurora glassmorphism: Morning Plan
python3 examples/bauhaus_form_colour.py out.png                    # Bauhaus geometric: Form & Colour
python3 examples/synthwave_coastline.py out.png                    # Retro synthwave: Coastline 1987
python3 examples/perler_strawberry_coaster.py out.png              # Perler beads: Strawberry Coaster
python3 examples/petroglyph_migration.py out.png                   # Petroglyph: Migration Season
python3 examples/tomb_harvest.py        out.png                    # Egyptian tomb painting: Harvest on the Nile
python3 examples/mosaic_harbor.py       out.png                    # Roman mosaic: The Day's Catch
python3 examples/stainedglass_seasons.py out.png                   # Stained glass: Window of the Seasons
python3 examples/illuminated_starchart.py out.png                  # Illuminated manuscript: Liber Stellarum
python3 examples/codex_ornithopter.py   out.png                    # Leonardo codex: The Ornithopter
python3 examples/silhouette_family.py   out.png                    # Silhouette: Shades of the Wren Household
python3 examples/letterpress_circus.py  out.png                    # Letterpress poster: The Circus Is Coming
python3 examples/constructivism_radio.py out.png                   # Soviet constructivism: Radio
python3 examples/artdeco_express.py     out.png                    # Art Deco: Night Express
python3 examples/comic_rocket.py        out.png                    # Golden-age comic: Rocket Squad
python3 examples/popart_cat_moods.py    out.png                    # Pop silkscreen: Six Moods of a Cat
python3 examples/lineprinter_launch.py  out.png                    # ASCII art (line printer): Liftoff Trace
python3 examples/lowpoly_canyon.py      out.png                    # Low poly: Canyon Run
python3 examples/stencil_kite.py        out.png                    # Stencil graffiti: Hold On
python3 examples/patch_camping.py       out.png                    # Embroidered patches: Three Nights Out
python3 examples/blueprint_lighthouse.py out.png                   # Blueprint: Halvard Rock Light
python3 examples/crayon_picnic.py       out.png                    # Children's crayon: My Weekend
python3 examples/crt_weather.py         out.png                    # Green-screen CRT: Bring an Umbrella?
python3 examples/thermal_kitchen.py     out.png                    # Thermal camera: Kitchen Heat Map
python3 examples/delft_canal.py         out.png                    # Delft tiles: The Gust
python3 examples/cave_hunt.py           out.png                    # Cave painting: The Hunt by the Fire
python3 examples/macpaint_garden.py     out.png                    # 1-bit paint program: Windowsill Garden
python3 examples/blackfigure_games.py   out.png                    # Greek black-figure vase: Games on a Vase
python3 examples/graphite_bicycle.py    out.png                    # Graphite pencil: The Bread Run
python3 examples/xray_luggage.py        out.png                    # X-ray: Security Check
python3 examples/rubberhose_morning.py  out.png                    # 1930s rubber hose: Seven O'Clock
python3 examples/linocut_snowy_village.py out.png                  # Linocut: Homeward, First Snow
python3 examples/vhs_birthday.py        out.png                    # VHS home video: Blow Out the Candles
python3 examples/flatvector_night_camp.py out.png                  # Flat vector: Night Camp
python3 examples/storybook_acorn.py     out.jpg --gif out.gif      # Storybook animation: An Acorn's Autumn
python3 examples/ballpoint_board_game.py out.png                   # Ballpoint doodle: Snakes & Ladders, Round 7
python3 examples/overlay_city_map.py    out.jpg --stages stages/   # Overlay sheets: Larkhaven on Foot
python3 examples/pastelui_packing.py    out.jpg --stages stages/   # Pastel UI: Pack Check
python3 examples/grading_math_quiz.py   out.jpg --stages stages/   # Exam grading: Unit Test, Graded
python3 examples/shadowpuppet_cuju.py  out.jpg --stages stages/   # Shadow puppetry: Cuju by Lamplight
python3 examples/penwash_neighbours.py  out.jpg --stages stages/   # Pen & wash: Sketchbook Neighbours
python3 examples/gouache_rainy_day.py   out.jpg --stages stages/   # Retro gouache: Rainy-Day Portraits
python3 examples/bluebook_shared_umbrella.py out.jpg --stages stages/   # Blue picture book: The Shared Umbrella
python3 examples/jiangnan_spring_water.py out.jpg --stages stages/   # Jiangnan garden: Spring Water Garden
python3 examples/drybrush_noodle_counter.py out.jpg --stages stages/   # Dry-brush blocks: Noodle Counter
python3 examples/twilight_paper_kite.py out.jpg --stages stages/   # Twilight storybook: The Kite at the Edge of Night
python3 examples/nocturne_lava_sea.py out.jpg --stages stages/     # Hatched nocturne: Lava Meets the Sea
python3 examples/obsidianui_reading_notes.py out.jpg --stages stages/   # Obsidian UI: Reading Notes
python3 examples/canvasboard_moving_plan.py out.jpg --stages stages/   # Canvas board: Moving Plan
python3 examples/flexoki_pour_over.py out.jpg --stages stages/     # Flexoki paper: Pour-over, in Five Diagrams
python3 examples/pencilbook_tortoise_crossing.py out.jpg --stages stages/   # Warm pencil storybook: The Tortoise Crossing
python3 examples/colortown_festival_steps.py out.jpg --stages stages/   # Colour town: Festival Steps After the Rain
python3 examples/pastelvignette_marmalade_scarf.py out.jpg --stages stages/   # Pastel vignette: The Marmalade Scarf
python3 examples/poetichalloween_ghost_jar.py out.jpg --stages stages/   # Poetic Halloween: The Ghost in the Jar
python3 examples/oilpastel_warm_cup.py out.jpg --stages stages/    # Oil-pastel portrait: Something Warm to Hold
python3 examples/sketchbook_reading_hour.py out.jpg --stages stages/   # Sketchbook doodle: The Reading Hour
python3 examples/sketchbook_kite_day.py out.jpg --stages stages/   # Sketchbook doodle: Kite Day (16:9)
python3 examples/spotillo_rainy_saturday.py out.jpg --stages stages/   # Flat spot illustration: A Rainy Saturday (--layout wide for 16:9)
python3 examples/grainbook_snow_walk.py out.jpg --stages stages/   # Grainy picture book: The Evening Walk (--layout wide for 16:9)
python3 examples/grainbook_duck_pond.py out.jpg --stages stages/   # Grainy picture book: Feeding the Ducks (16:9)
python3 examples/dreamhills_long_walk.py out.jpg --stages stages/   # Dreamy hills: The Long Walk (1:2 wallpaper, --preset night / noon)
python3 examples/dreamhills_long_walk.py out.jpg --layout wide      # Dreamy hills: 16:9 wide layout
python3 examples/sunlitgreen_window_seat.py out.jpg --stages stages/   # Sunlit greenery: The Window Seat (9:16, --layout wide, --preset late)
python3 examples/sunlitgreen_stream_steps.py out.jpg --stages stages/  # Sunlit greenery: Steps Down to the Stream (9:16, --layout wide for 16:9)
```
