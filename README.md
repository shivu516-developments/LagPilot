# LagPilot

LagPilot is a configurable Paper performance monitor with opt-in, limited cleanup of old dropped item stacks. It is designed to add very little work while the server is healthy.

## What it does

- Samples Paper's rolling TPS and average tick time every 15 seconds by default.
- Warns console and online operators only after a sustained threshold breach.
- `/lagpilot status` shows TPS, average tick time, heap use, players, and Paper world counters.
- `/lagpilot diagnose` compares the current snapshot with editable warning thresholds and suggests what to inspect.
- `/lagpilot reload` reloads `plugins/LagPilot/config.yml`.
- `/lagpilot cleanup` previews the effect; `/lagpilot cleanup confirm` removes eligible old dropped items.
- Optional automatic item cleanup is disabled by default. When enabled, it runs only after sustained lag, obeys the configured per-run cap and world list, and preserves item metadata and protected materials by default.

The plugin does not change spawn rates, simulation distance, redstone behavior, mob limits, or player settings. Those changes can disrupt gameplay and should follow a profiler result and the server's rules.

## Requirements and build

- Paper 1.21.11 or newer.
- Java 21 to build and for Paper 1.21.11. Paper 26.1+ requires Java 25 to run.
- Gradle 9.9.2 or newer to rebuild the source.

## GitHub publishing

Unzip the GitHub package and publish the `LagPilot/` project folder as your repository contents. It includes the Java source, config, build files, license, and the ready-built JAR in `release/`.

For a download button, create a GitHub Release and attach `release/LagPilot-1.0.0.jar`. Do not unzip the JAR; put that file in the Paper server's `plugins/` folder.

## Install the ready-to-use jar

1. Put `LagPilot-1.0.0.jar` in the root `plugins/` folder of your Paper server. Do not put the source ZIP there.
2. Restart the server. The plugin creates `plugins/LagPilot/config.yml` on startup.
3. Edit the config, then run `/lagpilot reload` in the server console, or restart again.
4. Run `/lagpilot status` to see the performance snapshot.

Only someone with access to the server files or hosting panel can install a plugin on that server.

To rebuild the JAR from this directory, run:

```sh
gradle jar
```

The plugin jar will be written to `build/libs/LagPilot-1.0.0.jar`. Copy it into the server's `plugins/` folder, restart Paper, and edit `plugins/LagPilot/config.yml`.

This bundle contains source code rather than a prebuilt jar. The build needs Gradle and access to Paper's Maven repository.

## Commands

All commands require `lagpilot.admin` (operators by default). Set `lagpilot.alerts` to control who receives sustained-lag messages.

```text
/lagpilot status
/lagpilot diagnose
/lagpilot reload
/lagpilot cleanup
/lagpilot cleanup confirm
```

For a useful profile, use Spark to capture a 60-second sample during the lag and inspect the report before changing server limits. LagPilot's diagnosis is a snapshot and cannot identify every cause of a short spike.

## Memory and expectations

No plugin can promise zero lag. Tick speed depends heavily on CPU performance, loaded chunks, farms, other plugins, storage, and player activity; RAM alone does not determine TPS. If 16 GB is the machine's total memory, do not assign all of it to the Java heap: the operating system, Java native memory, and other processes need room too. Check the actual heap and GC report before changing `-Xmx`.

## Notes

- The periodic monitor reads Paper counters only. It does not walk every chunk or entity during normal operation.
- The status and diagnose commands read aggregate Paper world counters. Cleanup does iterate loaded item entities, so it is off by default and capped per run.
- Cleanup can remove ordinary dropped items. Keep it disabled unless the server's rules clearly explain that behavior. Protected-material and metadata settings are editable in `config.yml`.
- The implementation uses Paper API only and avoids NMS/reflection, which helps across the 1.21.11-to-26.x server transition.
- `api-version: 1.21.11` makes Paper reject older server versions; Paper's plugin descriptor supports minor API versions from 1.20.5 onward.

## References

- [Paper setup and Java requirements](https://docs.papermc.io/paper/getting-started/)
- [Paper plugin project setup](https://docs.papermc.io/paper/dev/project-setup/)
- [Paper plugin descriptor and API version](https://docs.papermc.io/paper/dev/plugin-yml/)
- [Paper 1.21.11 Server API](https://jd.papermc.io/paper/1.21.11/org/bukkit/Server.html)
- [Paper 1.21.11 World API](https://jd.papermc.io/paper/1.21.11/org/bukkit/World.html)
