# nyxvamp (starship)

a minimalist theme collection, inspired by a blend of gothic and emo aesthetics with transfem symbolism. it combines deep purples and soft yellows with neutral tones to create strong contrasts and a comfortable coding environment that reflects individuality.

## variations

1. **veil**: versatile theme for both day and night, featuring bright accents on a dark background.

2. **obsidian**: dark theme for focused nighttime coding sessions.

3. **radiance**: light theme optimized for daylight use, ensuring excellent readability.

4. **jhujuba**: pink-tinted mid-dark theme, sweeter than veil.

## usage

1. download one of the theme files:
   - `nyxvamp-veil.toml`
   - `nyxvamp-obsidian.toml`
   - `nyxvamp-radiance.toml`
   - `nyxvamp-jhujuba.toml`

2. add the palette to your starship configuration (`~/.config/starship.toml`):
   ```toml
   # Import the nyxvamp palette (choose one variant)
   # For veil variant:
   palette = "nyxvamp_veil"
   
   # For obsidian variant:
   palette = "nyxvamp_obsidian"
   
   # For radiance variant:
   palette = "nyxvamp_radiance"
   
   # For jhujuba variant:
   palette = "nyxvamp_jhujuba"
   ```

3. include the palette file in your starship config:
   ```toml
   # At the top of your starship.toml, add:
   # For veil variant:
   "$schema" = 'https://starship.rs/config-schema.json'
   
   # Then copy the contents of the chosen nyxvamp-*.toml file
   # into your starship.toml, or include it via:
   format = "$all"
   palette = "nyxvamp_veil"  # or nyxvamp_obsidian, nyxvamp_radiance, nyxvamp_jhujuba
   
   # [palettes.nyxvamp_veil] section goes here...
   ```

## contribution

if you have suggestions or improvements, feel free to contribute or reach out.
