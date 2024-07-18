## Updated Config Values

### General Settings

- **`stanley.activate.temperature_management`**
  - **Value:** `true`
  - **Description:** Enables temperature management system.

### Temperature Adjustments

- **`temperature.snowball`**
  - **Value:** `0.01F`
  - **Description:** Temperature adjustment when hit by a snowball.

- **`temperature.leather.protects_temperature`**
  - **Value:** `true`
  - **Description:** Leather armor protects against temperature changes.

- **`temperature.leather.protection_percentage`**
  - **Value:** `0.01F`
  - **Description:** Percentage of temperature protection provided by each piece of leather armor.

### Seasonal Effects

- **`temperature.season.affects_temperature`**
  - **Value:** `true`
  - **Description:** Seasonal changes affect player temperature.

- **`temperature.season.spring.value`**
  - **Value:** `0.0F`
  - **Description:** Temperature adjustment value for spring season.

- **`temperature.season.summer.value`**
  - **Value:** `0.04F`
  - **Description:** Temperature adjustment value for summer season.

- **`temperature.season.fall.value`**
  - **Value:** `0.0F`
  - **Description:** Temperature adjustment value for fall season.

- **`temperature.season.winter.value`**
  - **Value:** `-0.05F`
  - **Description:** Temperature adjustment value for winter season.

### Biome-specific Adjustments

- **`temperature.biome.affects_temperature`**
  - **Value:** `true`
  - **Description:** Biome type affects player temperature.

- **`temperature.biome.desert`**
  - **Value:** `2.0F`
  - **Description:** Temperature adjustment value for desert biome.

- **`temperature.biome.forest`**
  - **Value:** `-0.015F`
  - **Description:** Temperature adjustment value for forest biome.

- **`temperature.biome.Taiga`**
  - **Value:** `-0.1F`
  - **Description:** Temperature adjustment value for taiga biome.

- **`temperature.biome.nether`**
  - **Value:** `5.0F`
  - **Description:** Temperature adjustment value for nether biome.

- **`temperature.biome.boreal_forest`**
  - **Value:** `0.0F`
  - **Description:** Temperature adjustment value for boreal forest biome.

- **`temperature.biome.birch_forest`**
  - **Value:** `0.0F`
  - **Description:** Temperature adjustment value for birch forest biome.

- **`temperature.biome.plains`**
  - **Value:** `0.0F`
  - **Description:** Temperature adjustment value for plains biome.

- **`temperature.biome.swanp_land`**
  - **Value:** `-1.0F`
  - **Description:** Temperature adjustment value for swamp land biome.

- **`temperature.biome.caatinga`**
  - **Value:** `-0.01F`
  - **Description:** Temperature adjustment value for caatinga biome.

### Weather-related Effects

- **`weather_affects_temperature`**
  - **Value:** `true`
  - **Description:** Weather conditions affect player temperature.

- **`on_weather.waterRain`**
  - **Value:** `-0.1F`
  - **Description:** Temperature adjustment value during rain.

- **`on_weather.overworldRain`**
  - **Value:** `-0.1F`
  - **Description:** Temperature adjustment value during overworld rain.

- **`on_weather.waterStorm`**
  - **Value:** `-0.2F`
  - **Description:** Temperature adjustment value during storm in water.

- **`on_weather.overworldStorm`**
  - **Value:** `-0.1F`
  - **Description:** Temperature adjustment value during overworld storm.

- **`on_weather.overworldSnow`**
  - **Value:** `-0.2F`
  - **Description:** Temperature adjustment value during overworld snowfall.

- **`on_weather.overworldWinterSnow`**
  - **Value:** `-0.3F`
  - **Description:** Temperature adjustment value during overworld winter snowfall.

- **`on_weather.waterWinterSnow`**
  - **Value:** `-0.4F`
  - **Description:** Temperature adjustment value during winter snow in water.

### Player Over Block Effects

- **`player_over_block_affects_temperature`**
  - **Value:** `true`
  - **Description:** Player standing over specific blocks affects temperature.

- **`on_player_over.iceBlock`**
  - **Value:** `-0.03F`
  - **Description:** Temperature adjustment value when player stands over ice block.

- **`on_player_over.snowBlock`**
  - **Value:** `-0.05F`
  - **Description:** Temperature adjustment value when player stands over snow block.

### Other Effects

- **`temperature.snowball_affects_temperature`**
  - **Value:** `true`
  - **Description:** Snowball hits affect player temperature.

---

These configuration values govern how temperature changes occur in the game based on biomes, seasons, weather conditions, player actions, and equipment. Adjustments can either increase or decrease the player's temperature, influencing gameplay dynamics accordingly.
