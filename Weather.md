# Walkdown Plant: the weather

The plant model steps the weather (milestone WX1): a chain of weather kinds per clock hour and season, and the values each kind drives with their lags. Milestone WX3 draws and plays it. The spec is `docs/plant3d/REALISM.md` §5.4 and §5.5; the decisions are 0073, 0057 and 0060.

- **Free play** has weather: the two day-shift scenarios (`shift_cold` in summer, `shift_wtp` in spring) follow the season's chain from the world seed. The instructor's panel has a button per kind.
- **Seen:** the haze thickens to the model's visibility, sand-coloured in dust and grey in rain, and washes the sky. The sun dims with the model's sunlight. Rain streaks or blown sand fall round the camera, never under a roof. Surfaces under the sky get wet (puddles and drops' rings on the laptop tier) or dusty.
- **Heard:** rain (also on the roofs indoors), blown sand, the wind by its speed, and thunder after a lightning flash, delayed by the strike's distance.
- **The same for every player:** everything follows the model's values, and the lightning's flashes come from the model's steps and the world seed, never from a device's own random numbers.

These pictures are from the laptop (full tier, the plant without its baked lightmap), taken with `weather=KIND` at 05:00, before sunrise in the model.

| | Between the turbine hall and the transformers | The yard by the pipe rack |
|---|---|---|
| Clear | ![clear](images/weather/clear_yard.jpg) | ![clear](images/weather/clear_ground.jpg) |
| Dust haze | ![dust haze](images/weather/dust_haze_yard.jpg) | ![dust haze](images/weather/dust_haze_ground.jpg) |
| Sandstorm | ![sandstorm](images/weather/sandstorm_yard.jpg) | ![sandstorm](images/weather/sandstorm_ground.jpg) |
| Rain | ![rain](images/weather/rain_yard.jpg) | ![rain](images/weather/rain_ground.jpg) |
| Thunderstorm | ![thunderstorm](images/weather/thunderstorm_yard.jpg) | ![thunderstorm](images/weather/thunderstorm_ground.jpg) |

## Measured on the Note 9 (WX3, 2026-11-02)

The frames walk among the crews at work (`crews=1`), 600 s, each a first start after the phone cooled (test-signed builds without the baked lightmap, as the other Note 9 walks):

| Run (battery at start) | Mean frame | At 60 fps | GPU median | Frames over 100 ms |
|---|---|---|---|---|
| Clear (28.3 °C) | 25.70 ms | 49.25 % | 19.7 ms | 0 |
| Clear (29.3 °C) | 26.63 ms | 44.60 % | 20.9 ms | 0 |
| Sandstorm (25.1 °C) | 25.94 ms | 48.10 % | 20.0 ms | 0 |
| Sandstorm (29.6 °C) | 28.45 ms | 37.20 % | 22.6 ms | 0 |

- The weather adds one draw pipeline for the particles, compiled at the start's hidden frame.
- A sandstorm costs the GPU about +1.0 ms: the clear runs average 20.3 ms and the sandstorm runs 21.3 ms. The budget is +2 ms. Between two runs of the same weather, the phone itself varies by as much.
- The package grew by 0.3 MB, to 121.0 MB of 250 MB.
