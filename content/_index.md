---
title: "Bingus SMP Season 10"

heroLead: "Experience Season 10"

heroButtons:
  - label: "Download Modpack"
    url: "https://www.curseforge.com/minecraft/modpacks/bingus-smp-season-10-evolution"
    style: "primary"
  - label: "Discord"
    url: "https://discord.gg/rK7Hn6X2Mm"
    style: "outline"
---

<div id="minecraft-status" style="max-width: 550px; margin: 2rem auto; padding: 1.5rem; border: 1px solid #64748b55; border-radius: 12px; background: rgba(128,128,128,0.08);">

  <div style="display:flex; justify-content:space-between; align-items:center;">
    <strong>Bingus SMP Server Status</strong>
    <span id="server-status" style="color:#d4a72c; font-weight:600;">Checking...</span>
  </div>

  <div style="display:flex; justify-content:space-between; margin-top:1rem;">
    <div>
      <small>PLAYERS ONLINE</small>
      <div id="server-players" style="font-size:1.8rem; font-weight:bold;">-- / --</div>
    </div>
    <div>
      <small>VERSION</small>
      <div style="font-weight:bold;">1.21.1 NeoForge</div>
    </div>
  </div>

  <hr style="margin:1rem 0; opacity:0.2;">

  <div style="display:flex; justify-content:space-between; font-size:0.85rem;">
    <span>Server IP</span>
    <strong>104.194.11.115:2288</strong>
  </div>

  <div style="font-size:0.75rem; margin-top:0.75rem; opacity:0.65;">
    Last checked: <span id="server-last-checked">Waiting...</span>
  </div>
</div>

<script>
(async function() {
  const api = "https://api.mcstatus.io/v2/status/java/104.194.11.115:2288?query=false";

  async function checkServer() {
    const status = document.getElementById("server-status");
    const players = document.getElementById("server-players");
    const checked = document.getElementById("server-last-checked");

    try {
      const response = await fetch(api);
      if (!response.ok) throw new Error("API error");

      const data = await response.json();

      if (data.online) {
        status.textContent = "Online";
        status.style.color = "#22c55e";
        players.textContent = `${data.players.online} / ${data.players.max}`;
      } else {
        status.textContent = "Offline";
        status.style.color = "#ef4444";
        players.textContent = "0 / --";
      }

      checked.textContent = new Date().toLocaleTimeString();

    } catch (error) {
      status.textContent = "Status unknown";
      status.style.color = "#d4a72c";
      players.textContent = "-- / --";
      checked.textContent = "Unable to check";
    }
  }

  checkServer();
  setInterval(checkServer, 60000);
})();
</script>



## Welcome to the Bingus SMP Season 10

Every season brings something new, Season 10 brings it all into one
through evolution. Where players must evolve through the ages of evolution through different mods and technology.

## Evolution

Season 10 adds a new progression system that takes you from the basics of iron tools to mechanical engineering with the Create mod to unlocking Eletricity with Mekanism and digital storage with Applied Energistics 2 all the way to finally going Quantum and unlocking Draconic Evolution

## What to Expect

- Over 200 Mods
- Custom Items, Blocks and Fluids
- Modified Recipes and brand new ones
- 4 Distinct Tech mods
- Performance focused for best play
- A relaxing mutliplayer community

## How to join?

You can download the pack directly off of curseforge or use this link!

[Download the Modpack](https://www.curseforge.com/minecraft/modpacks/bingus-smp-season-10-evolution)

With the server already built into the pack directly for ease of joining!


## Want updates about are upcoming news?

Visit are blog to see updates about coming updates or maintance or other news! Or join are discord to get updates even faster than are blog posts!

[View All Blog Posts](/posts/)

Or want to see screen shots from are current season or even past seasons?

[View Gallery](/gallery/)