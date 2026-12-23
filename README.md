# Vladimir Kadakh · Unity & C#

I’ve developed games for PC and mobile since 2020. I specialise in multiplayer gameplay and Unity Editor tools. I’ve also led mobile projects from prototype to release.

[Gameplay code](#gameplay-code) · [Editor tools](#editor-tools) · [Mobile games](#mobile-games)

## [Lost in Extraction](https://lostinextraction.com/) · Multiplayer FPS

**Unity Developer, SP Interactive** · I wrote gameplay code in C# that runs on both the Unity client and the game server.

- **Joining a raid.** I implemented the transition from login to gameplay. The server applied the player’s loadout before sending the first state snapshot. The client enabled controls only after receiving confirmation that the session was ready.
- **Networked climbing.** I implemented ladder movement with client-side prediction and server reconciliation, synchronised climbing animations and built test scenes to reproduce movement bugs.
- **Navigation.** I built the real-time map and minimap with world markers, area labels and touch controls.

## Gameplay code

**Gang of Faceless** · How should an enemy choose between a cheap attack on a nearby target and a stronger attack on a wounded one?

The AI checks which attacks are valid for each target, then scores them using damage, remaining health, path length, action cost, cooldown and status effects. A ScriptableObject stores scoring weights by unit type. When several options score within 0.01 of the best result, the AI picks one at random.

[Attack scoring](https://github.com/VladTempest/p5.1_gang_of_faceless/blob/2f69209002e3d6d09a9b51692e4cd111a75e7047/Assets/Scripts/FightScripts/AI/GridRatingEstimator.cs#L111-L139) · [Unit weights](https://github.com/VladTempest/p5.1_gang_of_faceless/blob/2f69209002e3d6d09a9b51692e4cd111a75e7047/Assets/Scripts/FightScripts/Actions/ActionsSO/GridEstimationWeightsSO.cs) · [Tie-breaking](https://github.com/VladTempest/p5.1_gang_of_faceless/blob/2f69209002e3d6d09a9b51692e4cd111a75e7047/Assets/Scripts/FightScripts/AI/GridRatingEstimator.cs#L97-L109)

## Editor tools

| C# source | What it does |
| --- | --- |
| [Scene Selector](https://github.com/VladTempest/com.mnuinteractive.sceneselector/blob/b2eae34ad0c37c091888a1e684ff03020f2e1c3c/SceneSelector/Editor/SceneSelectorToolbar.cs#L43-L89) | Switches scenes from an editor window and prompts to save pending changes before opening another scene. |
| [Root Debug Visuals](https://github.com/VladTempest/com.mnuinteractive.rootdebugvisuals/blob/e24739c05ead4c5c1a5f98d1b896c0c488ed94d5/Editor/RootDebugVisualizer.cs#L92-L135) | Draws wireframe boxes and spheres in the Scene view to make empty root objects visible, with or without a collider. |
| [Spell’em Up! · Spawner Inspector](https://github.com/VladTempest/Spell-Em-Up-Released/blob/afb36993adf70bf72c48c54f8957540dd5feb801/Assets/Editor/EnemySpawnerEditor.cs#L8-L27) | Shows only the settings relevant to the selected spawn shape, cycle and trigger. For example, switching from a timer to a button replaces the delay field with a key selector. |

## Mobile games

**EVEGOPLAYON · Lead Unity Developer**

I led gameplay and UI development on mobile projects including *Witch’s Potion Shop*. I used playtests to decide which mechanics to keep for soft launch and shipped builds to mobile stores.

**[Panoramik Games](https://panoramikgames.com/) · Unity Developer**

I built shared Unity packages, automated builds and extended uGUI and animation systems across projects.

| Game | Links |
| --- | --- |
| Mighty Party | [Google Play](https://play.google.com/store/apps/details?id=com.panoramik.mightyparty) · [App Store](https://apps.apple.com/us/app/mighty-party-battle-heroes/id1163805393) |
| Auto Brawl Chess | [Google Play](https://play.google.com/store/apps/details?id=com.panoramik.autochess) · [App Store](https://apps.apple.com/us/app/auto-brawl-chess-battle-royale/id1495162677) |
| LYSSA | [Google Play](https://play.google.com/store/apps/details?id=com.panoramik.lyssa) · [App Store](https://apps.apple.com/us/app/lyssa-goddess-of-rage/id6469112395) |
| Radiance | [Launch announcement on LinkedIn](https://www.linkedin.com/posts/panoramik-games_radiance-techlaunch-gamedevcommunity-activity-7133769943329722368-QCPK) |

---

Earlier work · [Sweet Rush — Unity prototype, 2021](https://github.com/VladTempest/PORTFOLIO-KADAKH-V-A/tree/3c84981010b52362f1f64bbba9ae927aa327e047/Games/Prototype%20SweetRush%203_1_2021)
