### Gentlemen's agreement and communication

There is no hard technical quota enforcement; we rely on a community agreement:

- Be considerate with disk, CPU, and memory usage on shared servers (you are not the only one).
- If you anticipate a temporary spike (e.g., close to a deadline), communicate early with the maintainers and peers.
- Ask explicitly if boundaries can be temporarily increased on a given server, and for how long.
- After the peak, clean up artifacts (logs, waves, simulations, checkpoints) and return within the usual bounds.

> Tip: If your disk usage warning is red/orange on login, consider archiving and moving large artifacts off the server, or deleting unneeded simulation/synthesis/fault-simulation outputs that can be regenerated.

## Disk Quota Banner
Monitoring and regulating the user's disk usage as we have seen has been proven a very critical task, time by time and since no policy exists on user quota we rely on some "gentlemen's agreement" that someone always somehow violates for his/her own reasons. 

### What the login banner shows

In addition to disk usage, the login banner reports key system/resource indicators so you can self-regulate your footprint in shared environments:

- The current CPU usage in the last 15 minutes
- Total system RAM usage and swap usage
- System temperature (to help spot thermal stress)
- Your footprint on the hard disks
- The machine's info and uptime

Treat these as guidance to avoid overloading shared servers and to spot when your jobs might be causing contention.
