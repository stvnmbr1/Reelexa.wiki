**mqtt-sender**

will publish values to channels, similar to api path, every 30 seconds. This allows other platforms to subscribe to eg temperature readings from reef-pi 

**Send commands to mqtt-launcher**

CHANNEL:
* payloads

GET :
* settings
* info
* capabilities
* telemetry
* dashboard
* errors
* health_stats
* pwm_profiles
* equipment
* lights
* temperature
* ATOs
* phs
* dosers
* timers
* macros
* drivers
* display
* camera [config, list, latest]
* connectors
* inlets
* jacks
* analog_inputs

PROM:
* temperature - optional: [average time]
* ATO - optional: [average time]
* PH - optional :[average time]

POST:
* macro [macroname]
* timer [timername]
* admin [poweroff, reboot, reload]
* display [on, off]
* settings [payload]
* telemetry [payload]
* dashboard [payload]
* pwm_profiles [id && payload]
* camera [config, shoot]
* connectors
* inlets
* jacks
* analog_inputs

PUT:
* settings [payload]
* equipment [payload]
* lights [payload]
* temperature [payload]
* ATOs [payload]
* phs [payload]
* dosers [payload]
* timers [payload]
* macros [payload]