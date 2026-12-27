---
name: "genshin-build-checker"
description: "Check every Genshin Impact character build from HoYoLAB against the Genshin Impact Helper Team guide and write a report with fixes and a farming plan."
---

# Genshin build checker

Compares the user's real builds (from HoYoLAB) against the Genshin Impact Helper Team recommendations, then writes a report.

## Before you start

Ask the user for these if they haven't said them. Never guess a UID or reuse one from an example.
- **Genshin UID** (bottom right corner of the game screen).
- **Server:** America = `os_usa`, Europe = `os_euro`, Asia = `os_asia`, TW/HK/MO = `os_cht`.
- **Which characters** to check. If they don't care, check level 80 and up.

They also need the Claude in Chrome extension, and to be logged in to HoYoLAB in Chrome with their Battle Chronicle turned on.

Report style: simple language (high school reading level), no em dashes, short, free fixes first.

Genshin Impact only.

## Step 1: Pull the user's builds from HoYoLAB (Chrome)

1. Load the Claude in Chrome tools in one ToolSearch call (tabs_context_mcp, tabs_create_mcp, navigate, computer, javascript_tool, get_page_text, tabs_close_mcp). If the extension is not connected, tell the user to install/sign in at claude.ai/chrome and restart Chrome.
2. Open a new tab at https://act.hoyolab.com/app/community-game-records-sea/index.html#/ys and wait a few seconds. The user must already be logged in. Never ask for their password.
3. Put the user's UID and server in the first line of this script. If they picked characters, list them in NAMES, like `['Kinich','Raiden Shogun']`. If NAMES is empty, it pulls everyone at MIN_LEVEL and up. Then run this in the tab with javascript_tool. It only reads data and uses the user's existing login:

```js
const RID='PUT_UID_HERE', SRV='PUT_SERVER_HERE', NAMES=[], MIN_LEVEL=80;
const H={'Content-Type':'application/json','x-rpc-app_version':'1.5.0','x-rpc-client_type':'5','x-rpc-language':'en-us'};
const API='https://bbs-api-os.hoyolab.com/game_record/genshin/api/character/';
const L=await (await fetch(API+'list',{method:'POST',credentials:'include',headers:H,body:JSON.stringify({role_id:RID,server:SRV,sort_type:1})})).json();
if(L.retcode!==0) throw new Error('HoYoLAB said: '+L.retcode+' '+L.message);
const want=NAMES.map(x=>x.toLowerCase());
const picked=new Set(L.data.list.filter(c=>want.length?want.some(w=>c.name.toLowerCase().includes(w)):c.level>=MIN_LEVEL).map(c=>c.id));
const ids=L.data.list.map(c=>c.id);
if(!picked.size) throw new Error('No matching characters. Check the names or lower MIN_LEVEL.'); let all=[], pmap={};
for (let i=0;i<ids.length;i+=10){const d=await (await fetch(API+'detail',{method:'POST',credentials:'include',headers:H,body:JSON.stringify({role_id:RID,server:SRV,character_ids:ids.slice(i,i+10)})})).json(); all=all.concat(d.data.list); Object.assign(pmap,d.data.property_map);}
const P=t=>(pmap[t]&&(pmap[t].filter_name||pmap[t].name))||t;
const ab={'CRIT Rate':'CR','CRIT DMG':'CD','Energy Recharge':'ER','Elemental Mastery':'EM','Healing Bonus':'Heal'};
const n=t=>(ab[P(t)]||P(t)).replace(' Percentage','%');
const out=all.filter(c=>picked.has(c.base.id)).map(c=>{const b=c.base,w=c.weapon,sets={};c.relics.forEach(r=>sets[r.set.name]=(sets[r.set.name]||0)+1);
const st=[...(c.base_properties||[]),...(c.selected_properties||[]),...(c.extra_properties||[]),...(c.element_properties||[])].filter(p=>!/^0\.0%$/.test(p.final)).map(p=>n(p.property_type)+'='+p.final).filter((v,i,a)=>a.indexOf(v)===i).join(',');
const rel=c.relics.map(r=>'P'+r.pos+' '+r.set.name+' +'+r.level+' '+r.rarity+'*: '+n(r.main_property.property_type)+'('+r.main_property.value+')['+(r.sub_property_list||[]).map(s=>n(s.property_type)+' '+s.value+'x'+s.times).join(', ')+']').join(' ');
return `## ${b.name} C${b.actived_constellation_num} L${b.level} | ${w.name} R${w.affix_level} L${w.level} | Sets: ${Object.entries(sets).map(([k,v])=>k+' x'+v).join(', ')}\nStats: ${st}\nRelics: ${rel}`;});
out.push('OTHER WEAPONS: '+all.filter(c=>!picked.has(c.base.id)).map(c=>`${c.base.name} L${c.base.level}: ${c.weapon.name} R${c.weapon.affix_level} L${c.weapon.level}`).join('; '));
while(document.body.firstChild) document.body.removeChild(document.body.firstChild);
const pre=document.createElement('pre'); pre.textContent=out.join('\n'); document.body.appendChild(pre); out.length;
```

4. javascript_tool output is cut off near 1,000 characters, so read the data with get_page_text instead (the script writes it into the page). Then close the tab.
5. If HoYoLAB returns an error, check the UID, the server, the login, and that Battle Chronicle is on. Tell the user which one to fix. Don't try to get around it.

Reading the data:
- P1 flower, P2 feather, P3 sands, P4 goblet, P5 circlet.
- `xN` after a substat = extra upgrades. Total rolls = N + 1.
- Crit numbers are OUTSIDE combat.
- Each piece shows its set, level and stars, so you can name the exact piece that breaks a set.
- OTHER WEAPONS lists what everyone else is holding. Use it to suggest free swaps from characters that look unused (low level), and tell the user to skip the swap if they use that character.

## Step 2: Read the recommended builds (guide website)

Guide: https://genshin-impact-helper-team.github.io/genshin-builds/en

Read the public pages in a Chrome tab, one character at a time, only for the characters being checked. Do not clone or download the guide's GitHub repo: its license doesn't allow that for this use.

1. Open the guide's home page and find each character's link there. Links don't always match the in-game name (Raiden Shogun is `/en/shogun-raiden`, Kokomi is `/en/sangonomiya-kokomi`), so don't guess them.
2. Open the character's page and read it with get_page_text. It has Weapons, Artifact Sets, Artifact Stats (main stats and substats), Talents and Notes.
3. Some characters have more than one build (Raiden has DPS & Energy Support, and Hyperbloom). Use the buttons under the character's name to switch. Pick the build that fits how the user built them.
4. The page text leaves out the collapsed notes at the bottom (Weapons notes, Artifact sets notes, and so on). They hold team requirements and hidden mechanics, so always read them. After picking the build, run this, then use get_page_text again and look under EXTRA NOTES:

```js
document.getElementById('extra-notes')?.remove();
const notes=[...document.querySelectorAll('main details')].filter(d=>d.checkVisibility()).map(d=>d.textContent.replace(/\s+/g,' ').trim());
const box=document.createElement('pre'); box.id='extra-notes'; box.textContent='EXTRA NOTES\n'+(notes.join('\n')||'none');
document.querySelector('main').appendChild(box); notes.length;
```

5. A character marked WIP has no guide yet. Say so in the report instead of making up a build.

Put what you learn in your own words. Don't copy the guide's notes or full rankings into the report. Link to the character's page instead.

## Step 3: Compare (watch these traps)

Check, for each character the user picked: weapon level, set count (4 pieces actually equipped), main stats vs guide, crit ratio, the key stat for supports (ER, EM, HP, ATK target), and dead substats (HP/DEF on ATK scalers, crit on EM supports).

Hidden in-combat stats the stat page does NOT show. Always adjust before judging crit. This list can go out of date after game patches, so if the guide's page says something different, trust the guide:
- Obsidian Codex 4pc: +40% CRIT Rate (Mualani, Mavuika, Kinich). Don't call their crit low without counting this.
- Night of the Sky's Unveiling 4pc: +15% or +30% CRIT Rate with Lunar reactions.
- Blizzard Strayer 4pc: extra CRIT Rate on Cryo/Frozen enemies (Ayaka).
- Clorinde: hidden 20% CRIT Rate from A4.
- Kokomi: negative CRIT Rate is real (passive), not an error.
- Nicole needs 4,000 ATK for her full buff. Chevreuse's buff caps at 40,000 HP. Kuki hyperbloom wants 850 to 950 EM.

Support weapons (Favonius, Thrilling Tales) still work at level 1, but base ATK and ER stay tiny. Still worth flagging.

Main-stat rule: an artifact can never roll a substat that matches its main stat (no CRIT Rate sub on a CRIT Rate circlet, no ER sub on an ER sands). Only exception: flat ATK/HP/DEF subs can roll on ATK%/HP%/DEF% main pieces. Never flag a piece for missing that substat, and never suggest farming for it.

Count rolls from the data, never from memory. Double-check any number you quote.

## Step 4: Write the report

Make it a Docs artifact if you can, or a normal document if not.

Only cover the characters the user picked, and skip any section that would be empty. For 5 characters or fewer, keep it to one short page. Sections, in order:
1. Summary: one-line verdict + top 10 fixes ranked by impact
2. Free fixes: tables of unleveled weapons, +0 artifacts, broken sets (only 3 of 4 pieces)
3. Main DPS table: Character | Weapon | Set | Sands/Goblet/Circlet | Crit | Verdict, plus team-requirement notes
4. Sub-DPS and supports table: same, with Key stat instead of crit
5. Level 70 and below: one table by level (only if the user asked for those characters)
6. Farming priority: domains ranked by how many characters they help
7. Sources and limits: credit the Genshin Impact Helper Team and link their site

After writing, reread every crit claim against the hidden-stat list above before handing off.

## Step 5: Hand off

One short message: the link, the 2 or 3 biggest takeaways, and an offer to re-check after they farm. If the user shares an older report, say what improved since then. Close the tabs you opened.