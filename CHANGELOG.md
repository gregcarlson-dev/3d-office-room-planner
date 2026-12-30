# Changelog

## [2.2.0] — 2026-12-30

- **Much more realistic materials:** siding, brick, stone, shingles, grass and concrete were redrawn at four times the detail, with surface relief so mortar lines, lap siding and shingle edges catch the light.
- **Better light:** softer, sharper shadows, a sky that glows around the sun, distance haze, a gentle film-style colour grade and soft highlights. The scene opens at 4:30 PM for long late-day shadows.
- **Redesigned houses:** each of the five styles has its own trim, door colour and details (shutters, corner boards, gutters, downspouts, stone chimney on the cabin, dark modern trim), and the Suburban Brick now has a porch.
- **Trees** have fuller, natural-looking canopies with leaf texture.
- **Neighbour houses** have real siding, brick, windows and shingled roofs.
- **Fixed:** wide hip roofs were drawn skewed; preset houses now fit the 60 ft lot with a garage.
- Phones and low-memory devices skip the extra effects and use smaller shadow maps so the planner stays smooth.

## [2.1.0] — 2026-12-29

- **Any location:** search a city or ZIP, or use the device's location. The sun path, the clock and live weather follow the place you pick, which is saved only in your browser. Before, they were fixed to one hard-coded town.
- **Seasons:** spring, summer, fall and winter sun paths, so you can check winter shade before planting.
- **Correct sun timing everywhere:** solar time now uses the chosen place's own time zone, not a fixed Central-time offset.
- **Phone layout:** the two top panels no longer overlap on narrow screens.
- **Cost estimate** is labelled as typical U.S. new-build pricing.
- Removed personal details from furniture names.

## [2.0.0] — 2026-12-29

**Transformed: 3D Office Room Planner → Home Builder Simulator.** Same project, same repo — the single-room planner is now a whole-home builder.

- Multiple floors, designed room by room
- Choice of lot: suburban 60 × 120 ft, or 2 acres in the country
- Front- and back-yard landscaping with catalogs and presets
- Live cost estimate panel that updates as you design
- Sun-position engine, plus live weather via Open-Meteo
- Save and load designs as JSON
- The original office room, its furniture and presets carry over as a room in the default house

## [1.0.0] — 2026-12-27

- Original 3D Office Room Planner: lay out an 11.5 × 14.5 ft home office in 3D — 14-piece furniture catalog, layout presets including a "Current Room" preset matching the real space, custom piece builder, .obj/.glb model import, and sun-position simulation.
