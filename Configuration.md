## Minimal configuration:
```ini
[DiscordTokens]
bot = TOKEN

[bot]
alias = !
intents = 3
```
## Full configuration
```ini
# Bot tokens that should be run
[DiscordTokens]
bot = TOKEN

# Global bot configuration
[Discord]
# Status description 
presence = Watching how the world burns
# Activity type: none, playing, listening, watching, streaming etc
presence_type = 2
# Status like online afk dnd offline etc
status = dnd
# default message-based command prefix
alias = :
# URL if presence type is streaming
url =
# Explicit API version
api_version =10

# token-specific configuration, has to be exactly same as key in DiscordTokens
[bot]
# Explicit intents, currently in order to work as intended, at least 3 is required (so guild's cache can be initialized)
intents = 3

# SQL Database configuration settings
[Database]
# PostgreSQL is recommended. Others weren't tested
db = postgresql+psycopg2
user = postgres
password = postgres
location = localhost

# Supabase's settings for API access (via /rpc)
[Supabase]
url = sub.domain.top
apikey = API_KEY
token = SUPABASE_TOKEN

# Redis configuration. Recommended for cooldowns & data cache
[redis]
host = localhost

# Influx 2 configuration so usage tracking can be activated
[influx2]
url = sub.domain.top
org = user@domain.top
token = INFLUX_TOKEN
```

Omit any configuration you don't want to use, eg, don't include `[influx2]` section at all if you want to have it disabled