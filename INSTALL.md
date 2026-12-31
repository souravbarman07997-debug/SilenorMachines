# SilenorMachines

For Paper 26.3, Java 25, DZEconomy 2.4.0.
NOT YET COMPILED OR TESTED ON A SERVER. Use a test server or take a backup first.

## 1. Build the JAR with GitHub (works from a phone browser)
1. Sign in at github.com and create a new repository (Private is fine).
2. Add file > Upload files: upload SilenorMachines-source.zip. Keep that exact name, do not unzip. Commit.
3. Add file > Create new file. As the name type  .github/workflows/build.yml
   Paste in the whole of build.yml. Commit.
4. Open the Actions tab > Build JAR > wait for the green tick.
5. Open that run, scroll to Artifacts, download SilenorMachines-jar, unzip it. Inside is SilenorMachines.jar.

If the run is red: open the failed Build step, copy the lines containing ERROR and send them back.

## 2. Install
1. Stop the server.
2. Put SilenorMachines.jar in /plugins, beside DZEconomy 2.4.0.
   WorldGuard + WorldEdit are optional (use versions that support your Paper).
3. Start the server. plugins/SilenorMachines/config.yml is created automatically.
4. Run /machine shop.

Updating from an older SilenorMachines: your existing config.yml is kept. Delete it (after copying your prices) to get the new settings.

## How it behaves
- /drop builds the machine 3 blocks in front of you. It needs a clear 3x3 spot on solid ground.
- Deploying is refused near world spawn (48 blocks by default), in disabled worlds, and if the machine
  or its target area touches a WorldGuard region. If you test near spawn, walk away or lower spawn-protection-radius.
- The attack lands 24 blocks ahead of the machine (target-distance).
- Anyone can right-click the button, once. The machine disappears after 180 seconds.
- Block damage is off by default. If you turn it on (block-damage: true), unprotected blocks are destroyed permanently.
- Currency is DZEconomy MONEY.
- Machine ids for /machine give: orbital, meteor, tnt_rain, missile, black_hole, lightning, air_strike, laser, earthquake, nuclear.
- If the server crashes while a machine is out, its blocks are cleaned up on the next start.

## Test checklist
[ ] Server log shows SilenorMachines enabled with no errors
[ ] Shop opens; buy each of the 10; balance drops by the price once
[ ] Full inventory: purchase refused, no charge; not enough money: refused
[ ] /drop builds the machine and does not attack
[ ] A non-op presses the button: attack runs; second press refused
[ ] All 10 abilities look and sound right
[ ] Second player cannot deploy while one machine exists
[ ] Machine gone after 180s, activated or not
[ ] Cooldown still counting after relog and after restart
[ ] /drop refused inside a WorldGuard region
[ ] /machine reload, give, cooldown; admin commands refused for non-ops
