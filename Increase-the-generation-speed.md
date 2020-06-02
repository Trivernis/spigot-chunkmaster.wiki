# How to tweak the settings for maximum speed

The speed of the generation heavily depends on the type of server you are using as well as the cpu itself.
On spigot you can't expect the plugin to have much performance for two reasons:

- the whole generation process is single threaded
- the api doesn't provide a stable method to check if a chunk is generated

For that reason its recommended ot use [papermc](https://papermc.io) which doesn't have those two flaws.

The maximum expected speed one can reach is about 40 chunks/second.

The settings that resulted in the greatest speed so far are:

(incomplete plugin.yaml)
```yaml
generation:
    period: 1
    chunks-per-step: 200
    chunk-skips-per-step: 1000
    mspt-pause-threshold: 500
    max-pending-chunks: 400
    max-loaded-chunks: 1000
```

You can try to tweak those settings for your own system with the following rules:

(incomplete plugin.yaml)
```yaml
generation:
    period: 1                   # << the smaller the better (must be at least 1)
    chunks-per-step: 200        # >> the greater the better (increases cpu usage drastically)
    chunk-skips-per-step: 1000  # >> the greater the better (no impact on spigot)
    mspt-pause-threshold: 500   # >> the greater the better (the watchdog might kill your server)
    max-pending-chunks: 400     # >> the greater the better (shouldn't be bigger than the chunks-per-step)
    max-loaded-chunks: 1000     # >> the greater the better (increases ram usage)
```